# CIDCO WinEXE + Web

Two codebases in one repository:

| Folder | What it is |
|--------|------------|
| [`architect_WINexe/`](./architect_WINexe) | Windows `.exe` agent — picks up a local CSV, renames it to `companyId_timestamp_AQI.csv`, checks the remote path exists (does **not** create folders), and uploads |
| [`CIDCO_WEB/`](./CIDCO_WEB) | CIDCO web portal + SFTP intake + database — **poll1** files under `company/dd_mm_yyyy/hh-mm-ss.csv`, **poll2** runs the 10-step AQI ingestion and archives |

<!-- ARCH-OVERVIEW:START -->
## 🏗️ Architecture at a Glance

**Architect API portal (live):** [cidco-architect-portal.vercel.app](https://cidco-architect-portal.vercel.app) · Windows agent: `architect_WINexe/dist`

### Architecture diagram

```mermaid
flowchart LR
    subgraph AP["Architect PC"]
        CSV["readings.csv"] --> AG["CidcoAgent.exe (.NET 8)<br/>rename → companyId_timestamp_AQI.csv<br/>check remote path · SQLite log"]
    end
    subgraph AW["arch_web (Next.js)"]
        DASH["Architect API dashboard<br/>token-authenticated /api/architect/*"]
    end
    AG -->|SFTP · SSH.NET| IN["CIDCO SFTP server<br/>storage/inbox/"]
    DASH -->|HTTPS + access token| WEB
    IN --> P1["poll1<br/>sort into company/dd_mm_yyyy/hh-mm-ss.csv"]
    P1 --> P2["poll2<br/>10-step AQI ingestion"]
    P2 --> DB[("PostgreSQL (Prisma)<br/>companies · data_files")]
    P2 --> AR[("archive/")]
    WEB["CIDCO_WEB portal (Next.js)<br/>officer dashboards · AQI map"] --> DB
```

### Basic workflow

1. On the architect's PC, the **Windows agent** picks up the local CSV, renames it to `companyId_timestamp_AQI.csv`, checks that the remote folder exists (it never creates folders) and uploads it over **SFTP**.
2. Architects can also send readings through the **API portal** (`arch_web`) with an access token.
3. On the CIDCO server, **poll1** moves each file from the inbox into `company/dd_mm_yyyy/hh-mm-ss.csv`.
4. **poll2** runs 10 checks: new file, completeness, file type, filename, company registration, header columns, data rows, duplicates, store, archive. Each file gets a `fileStatus`.
5. CIDCO officers review the readings, AQI bands and site locations on the web portal.

### Tech stack

| Part | Technologies |
|---|---|
| Windows agent | C# / .NET 8, SSH.NET (SFTP), Microsoft.Data.Sqlite, xUnit |
| CIDCO web portal | Next.js, React, TypeScript, Tailwind CSS, Prisma, PostgreSQL |
| Intake | `ssh2` SFTP server, poll worker scripts (`tsx`), PM2 (`ecosystem.config.js`) |
| Architect API portal | Next.js, token-authenticated REST endpoints |
| Deployment | Docker, docker-compose, `deploy.sh`, Vercel (architect portal) |

### Algorithms

| Algorithm | Purpose |
|---|---|
| **10-step ingestion state machine** | Validates and stores each file; records the step that failed |
| **Header/column schema validation** | Rejects the wrong sheet once instead of one error per row |
| **Duplicate detection** | Same company + timestamp + relative path already archived |
| **CPCB AQI banding** | Maps readings to the six CPCB bands (Good → Severe) |
| **Haversine distance** | How far a delivery came from the registered site |
| **SHA-256 hashing** | File integrity and credential hashing |

No machine-learning model is used.
<!-- ARCH-OVERVIEW:END -->

## Flow

```
Architect PC                         CIDCO server
────────────                         ────────────
readings.csv
   │  rename → ABCD123_21_09_2026_16-02-00_AQI.csv
   │  check destination path exists (else log "does not exist")
   ▼
SFTP / portal upload ─────────────►  storage/inbox/
                                          │
                                     poll1 (npm run poll)
                                          ▼
                            company/dd_mm_yyyy/hh-mm-ss.csv
                                          │
                                     poll2
                                          ▼
                               DB (master + data) + archive/
                               fileStatus = steps 1–10 or CORRECT
```

## Databases (CIDCO_WEB)

**Master** (`companies`): `companyId`, `publicKey`, `privateKey`, `userId` (plus name / IP / optional file path).

**Data** (`data_files`): `companyId`, `timestamp`, `aqiData`, `fileStatus`, poll status, folder indexes.

## Build / run

```bat
cd architect_WINexe
build.bat
```

```bash
cd CIDCO_WEB
npm install
npm run db:migrate
npm run sftp    # intake
npm run poll    # poll1 + poll2 worker
npm run dev     # portal
```

See each folder’s README for details.
