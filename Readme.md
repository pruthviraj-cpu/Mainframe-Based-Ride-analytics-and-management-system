# Mainframe-Based Ride Analytics and Management System

An enterprise-grade, hybrid batch-processing and analytics platform uniting **IBM z/OS Mainframe technologies (JCL, DFSORT, TSO/E REXX, Enterprise COBOL 85, VSAM KSDS, ISPF)** with a **zero-database Python FastAPI backend**, **React 19 + Leaflet + Recharts dashboard**, and **Google Gemini AI Fleet Intelligence**, built on real New York City Taxi and Limousine Commission (NYC TLC) Yellow Taxi telemetry.

---

## 1. System Architecture

```
                         [ REAL NYC TAXI DATA ]
                       (NYC TLC Yellow Taxi CSV)
                                   |
                                   v
                     +----------------------------+
                     |   Python ETL Pipeline      |
                     |   (DataPreprocessing)      |
                     +--------------+-------------+
                                    |
          Generates 80-byte Fixed-Block Physical Sequential (PS) Files
                                    |
            +-----------------------+-----------------------+
            |                                               |
            v                                               v
FILE1_TRIP_DATA.ps (Raw)                        FILE2_DRIVER_DATA.ps (Raw)
- Timestamp, Trip ID (Cols 13-20),              - Driver ID, Trip ID (Cols 21-28),
  PU/DO Zones, Distance, Fare                     Duration (mins)
            |                                               |
            v                                               v
+----------------------------+                  +----------------------------+
|  JCL DFSORT SANITIZATION   |                  |  TSO/E REXX DEDUPLICATION  |
|  (JCL/SORTF1.jcl)          |                  |  (REXX/DEDUPF2.rexx)       |
|  - SORT FIELDS=(13,8,CH,A) |                  |  - Stem lookup dedup       |
|  - SUM FIELDS=NONE dedup   |                  |  - In-place QuickSort      |
+--------------+-------------+                  +--------------+-------------+
               | Clean & Sorted                                | Clean & Sorted
               v                                               v
      FILE1.SORTED (TRIPDATA)                         FILE2.SORTED (DRVDATA)
               |                                               |
               +-----------------------+-----------------------+
                                       |
                                       v
                      +---------------------------------+
                      |   COBOL 85 BALANCE-LINE ENGINE  |
                      |   (COBOL/RIDEANLZ.cbl)          |
                      |   - O(N+M) Single-Pass Merge    |
                      |   - Fixed-Point Revenue Split   |
                      |   - Speed >85 MPH / Low-Fare    |
                      |   - 265-Zone OCCURS Ranking     |
                      +----------------+----------------+
                                       |
        +------------------------------+------------------------------+
        |                              |                              |
        v                              v                              v
+-----------------------+      +-----------------------+      +-----------------------+
|  FILE3-MASTER-LEDGER  |      |  FILE4-FRAUD-REPORT   |      |   FILE5-SUMMARY-RPT   |
|  - Clean trip records |      |  - Speed > 85 MPH     |      |  - Totals & Revenue   |
|  - Driver Payout      |      |  - Dist>10mi & Fare<$5|      |  - Top 3 Hot Zones    |
|  - Platform Fee       |      |  - Quarantined audit  |      |  - IEBGENER Archive   |
+-----------+-----------+      +-----------------------+      +-----------------------+
            |
            v (IDCAMS REPRO / KEYS(8 0))
+------------------------------------+      +-----------------------------------------+
|  VSAM KSDS CLUSTER & ISPF PANEL    |      |  ZERO-DATABASE CLOUD & AI LAYER         |
|  - Z73984.RIDE.FILE3.VSAM          | ---> |  - FastAPI Direct 80-Byte Stream (8000) |
|  - COBOL/VSAMREAD.cbl O(1) Lookup  |      |  - Gemini AI Fleet Analytics            |
|  - ISPF/RIDEPAN.pnl (Options 1-9)  |      |  - React 19 + Leaflet + Recharts (5173) |
+------------------------------------+      +-----------------------------------------+
```

---

## 2. Quick Start: How to Run the Project

### Prerequisites
- **Python 3.11+**
- **Node.js 18+ & npm**
- *(Optional)* **Docker Desktop** (for containerized run)
- *(Optional)* **Zowe CLI** + IBM z/OS credentials (for live mainframe JCL submission & ISPF access)

### Option 1: Run Locally (Recommended for Development)

Open **two terminal windows** in the repository root:

#### Terminal 1 — Start the FastAPI Backend (Port `8000`)
```powershell
# Optional: configure your Gemini API key for live AI Fleet Intelligence
# Create a .env file in the project root containing:
# GEMINI_API_KEY=your_gemini_api_key_here

# Install backend dependencies (first time only)
pip install -r backend/requirements.txt

# Start FastAPI server (auto-generates datasets if missing)
python run_backend.py
```
> **Alternative direct Uvicorn command:**
> ```powershell
> cd backend
> python -m uvicorn main:app --host 127.0.0.1 --port 8000 --reload
> ```
- Backend API Health Check: `http://127.0.0.1:8000/api/health`
- Interactive Swagger Docs: `http://127.0.0.1:8000/docs`

#### Terminal 2 — Start the React 19 Frontend (Port `5173`)
```powershell
cd frontend
npm install
npm run dev -- --host 127.0.0.1 --port 5173
```
Open your browser at **`http://127.0.0.1:5173`**.

---

### Option 2: Run with Docker Compose
```powershell
docker compose up --build
```
- **Frontend:** `http://localhost:3000`
- **Backend API:** `http://localhost:8000`
- To stop containers: `docker compose down`

---

### Option 3: Run Local Batch Processing & Automated Test Suite
You can run the full COBOL-parity simulation and verify all 20 assertions locally without a mainframe connection:

```powershell
cd DataPreprocessing

# 1. (Optional) Generate clean (Batch B) and fraud/orphan stress (Batch C) test datasets
python generate_extra_files.py

# 2. Run the batch pipeline locally (produces FILE3, FILE4, FILE5, surge & formatted reports)
python process_data.py

# 3. Run the automated verification suite (20 assertions across NYC_RAW, BATCH_A, BATCH_C)
python test_rideanlz.py
```

---

## 3. Running on IBM z/OS Mainframe (Zowe CLI & ISPF Panel)

If you have an active IBM z/OS account (e.g., `Z73984` on `204.90.115.200`), use Zowe CLI and your 3270 emulator as follows:

### Step 1: Upload Code, JCL, REXX & ISPF Panels via Zowe CLI
```powershell
# Upload COBOL programs
zowe zos-files upload file-to-data-set "COBOL/RIDEANLZ.cbl" "Z73984.CBL(RIDEANLZ)"
zowe zos-files upload file-to-data-set "COBOL/VSAMREAD.cbl" "Z73984.CBL(VSAMREAD)"

# Upload JCL jobs
zowe zos-files upload file-to-data-set "JCL/DEFVSAM.jcl"   "Z73984.JCL(DEFVSAM)"
zowe zos-files upload file-to-data-set "JCL/ALLOCRIDE.jcl" "Z73984.JCL(ALLOCRID)"
zowe zos-files upload file-to-data-set "JCL/POPSEQ.jcl"    "Z73984.JCL(POPSEQ)"
zowe zos-files upload file-to-data-set "JCL/RUNRIDE.jcl"   "Z73984.JCL(RUNRIDE)"
zowe zos-files upload file-to-data-set "JCL/CMPLVSAM.jcl"  "Z73984.JCL(CMPLVSAM)"
zowe zos-files upload file-to-data-set "JCL/RUNVSAM.jcl"   "Z73984.JCL(RUNVSAM)"

# Upload REXX scripts & ISPF Panel
zowe zos-files upload file-to-data-set "REXX/DEDUPF2.rexx"  "Z73984.SOURCE(DEDUPF2)"
zowe zos-files upload file-to-data-set "REXX/SURGEPRC.rexx" "Z73984.SOURCE(SURGEPRC)"
zowe zos-files upload file-to-data-set "REXX/RIDEMAIN.rexx" "Z73984.SOURCE(RIDEMAIN)"
zowe zos-files upload file-to-data-set "ISPF/RIDEPAN.pnl"   "Z73984.PANELS(RIDEPAN)"
```

### Step 2: Submit VSAM Setup & Master Pipeline Jobs
```powershell
# Allocate sequential datasets & define/populate VSAM KSDS cluster
zowe zos-jobs submit data-set "Z73984.JCL(ALLOCRID)" --wait-for-output
zowe zos-jobs submit data-set "Z73984.JCL(POPSEQ)"   --wait-for-output
zowe zos-jobs submit data-set "Z73984.JCL(DEFVSAM)"  --wait-for-output

# Submit master workflow (or standalone COBOL + VSAM load)
zowe zos-jobs submit local-file "JCL/MASTERWF.jcl" --wait-for-output
```

### Step 3: Launch the Interactive ISPF Panel on 3270 Terminal
1. Connect to your 3270 emulator (e.g., `204.90.115.200`, User `Z73984`).
2. Press Enter to reach the **ISPF Primary Option Menu**.
3. To inspect the VSAM KSDS cluster (`.DATA` & `.INDEX`):
   - Enter **`3.4`**, type Dsname Level **`Z73984.RIDE.FILE3.VSAM*`**, and press **Enter**.
4. To launch the **NYC Taxi Ride Analytics & Fraud System** menu:
   - Enter **`6`** (TSO Command Shell) and run:
     ```tso
     EXEC 'Z73984.SOURCE(RIDEMAIN)'
     ```
   - Use Options **`1`–`9`** (or **`X`** to exit):
     - `1` — Master Financial Ledger (`Z73984.RIDE.LEDGER.FMT`)
     - `2` — Fraud Audit Report (`Z73984.RIDE.FRAUD.FMT`)
     - `3` — Executive Summary (`Z73984.RIDE.FILE5.SUMMARY`)
     - `4` — Driver Leaderboard (`Z73984.RIDE.DRIVERS.FMT`)
     - `5` — Dynamic Surge Pricing (`Z73984.RIDE.SURGE.FMT`)
     - `6` — View Execution Audit Log (`Z73984.RIDE.EXEC.LOG`)
     - `7` — Submit Batch Job (`Z73984.JCL(RUNRIDE)`)
     - `8` — Raw Fixed PS Master Ledger (`Z73984.RIDE.FILE3.LEDGER`)
     - `9` — VSAM KSDS Cluster (`Z73984.RIDE.FILE3.VSAM`)

---

## 4. Repository Layout

```text
.
├── backend/
│   ├── main.py                      # FastAPI REST bridge serving PS/VSAM data & uploads
│   ├── ai_service.py                # Google Gemini AI analytics + deterministic fallback
│   ├── Dockerfile                   # Backend container definition
│   └── requirements.txt             # FastAPI / Uvicorn / Pydantic dependencies
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx                  # Main UI: Trips, Drivers, Demand & Zones, AI, Console
│   │   ├── components/
│   │   │   ├── AiAnalyticsView.jsx  # Gemini AI Mobility & Driver Allocation tab
│   │   │   ├── AnalyticsView.jsx    # Temporal charts & NYC Taxi Zone heatmap
│   │   │   ├── DriversView.jsx      # Driver fleet earnings & rating leaderboard
│   │   │   ├── FileUploadModal.jsx  # Custom FILE1/FILE2 ingestion & pipeline trigger
│   │   │   ├── FraudThresholdControls.jsx
│   │   │   ├── MainframeConsoleView.jsx
│   │   │   ├── NycZoneMap.jsx       # Interactive Leaflet NYC Taxi Zone map
│   │   │   ├── TripDetailModal.jsx  # 80-byte record byte-offset & VSAM inspector
│   │   │   └── TripsTable.jsx       # Clean/Fraud ledger table with zone filtering
│   │   └── services/
│   │       ├── api.js               # REST client with graceful fallbacks
│   │       └── pdfReportGenerator.js
│   ├── Dockerfile
│   └── package.json
│
├── COBOL/
│   ├── RIDEANLZ.cbl                 # Core Balance-Line merge, settlement, fraud & zone ranking
│   ├── VSAMREAD.cbl                 # Random O(1) keyed lookup on VSAM KSDS cluster
│   └── README.md
│
├── JCL/
│   ├── MASTERWF.jcl                 # End-to-end conditional batch orchestration workflow
│   ├── SORTF1.jcl                   # DFSORT sanitization on FILE1 (Cols 13-20)
│   ├── RUNREXX.jcl                  # TSO/E IKJEFT01 batch REXX deduplication
│   ├── RUNCOBOL.jcl                 # Enterprise COBOL compile/link/go JCL
│   ├── RUNSURGE.jcl                 # REXX dynamic surge pricing batch job
│   ├── DEFVSAM.jcl                  # IDCAMS VSAM KSDS cluster definition & REPRO load
│   ├── ALLOCRIDE.jcl                # Allocate sequential output datasets
│   ├── POPSEQ.jcl                   # Populate sequential ledger dataset
│   ├── RUNRIDE.jcl                  # Execute RIDEANLZ + auto-load VSAM KSDS
│   ├── CMPLRIDE.jcl / CMPLVSAM.jcl  # Compile JCL via IGYWCL
│   └── RUNVSAM.jcl                  # Execute VSAMREAD random lookup
│
├── REXX/
│   ├── DEDUPF2.rexx                 # Associative stem dedup + in-place QuickSort
│   ├── SURGEPRC.rexx                # Dynamic zone surge multiplier calculation
│   └── RIDEMAIN.rexx                # Interactive ISPF panel driver script
│
├── ISPF/
│   └── RIDEPAN.pnl                  # 9-option 3270 ISPF menu panel
│
├── DataPreprocessing/
│   ├── script.py                    # ETL streaming NYC TLC Yellow Taxi CSV to 80-byte PS
│   ├── generate_extra_files.py      # Offline generator for Batch B & Batch C test suites
│   ├── process_data.py              # Local batch parity engine (supports implicit/explicit decimals)
│   ├── datastore.py                 # Zero-database in-memory 80-byte PS & VSAM parser
│   ├── mainframe_bridge.py          # Zowe CLI orchestration wrapper
│   ├── test_rideanlz.py             # 20-assertion automated verification suite
│   ├── FILE1_TRIP_DATA*.ps          # Raw NYC, Batch B (50), Batch C (65), & 150-record (_X) inputs
│   └── FILE2_DRIVER_DATA*.ps        # Matching driver telemetry datasets
│
├── docker-compose.yml
├── run_backend.py                   # One-command backend launcher
├── PRD.md                           # Product Requirements Document
└── README.md                        # Project guide & documentation (this file)
```

---

## 5. Backend REST API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Backend health check & z/OS batch status |
| `GET` | `/api/summary` | Executive KPI totals, 80/20 payouts, and record counts |
| `GET` | `/api/trips` | Cleaned master ledger & quarantined fraud trips (`?search=`, `?zone=`, `?include_fraud=`) |
| `GET` | `/api/drivers` | Fleet driver telemetry aggregated from ledger & sorted driver logs |
| `GET` | `/api/analytics/hourly` | 24-hour ride volume and revenue distribution |
| `GET` | `/api/analytics/zones` | Pickup/dropoff volume and average fares across NYC TLC zones |
| `GET` | `/api/fraud` | Quarantined transactions (`SPEED>85MPH` / `LOW-FARE`) |
| `GET` | `/api/vsam/metadata` | VSAM KSDS cluster configuration (`KEYS(8 0)`, `RECORDSIZE(80 80)`) |
| `GET` | `/api/vsam/query?trip_id=...` | Keyed point retrieval against the VSAM master ledger |
| `GET` | `/api/ai/analytics` | Gemini AI fleet intelligence (`?refresh=true` to bypass 5-min cache) |
| `POST` | `/api/upload-files` | Upload custom `FILE1` & `FILE2` `.ps`/`.csv` files (e.g., `FILE1_TRIP_DATA_X.ps`) and run pipeline |
| `POST` | `/api/pipeline/run` | Re-run batch pipeline with custom fraud thresholds |
| `GET` | `/api/pipeline/logs` | Real-time mainframe batch spool execution log |

---

## 6. How Data Flows (80-Byte Fixed-Block Example)

Every sequential and VSAM record uses strict `RECFM=FB, LRECL=80` formatting:

1. **Raw Input Feeds:**
   - **FILE1 (`TRIPDATA`)** — `TRIP-ID` at cols `13–20`, timestamp `01–12`, PU/DO zones `21–26`, distance & fare `27–38`:
     ```text
     202101010021TR0000022301810096104589                                            
     ```
   - **FILE2 (`DRVDATA`)** — `DRIVER-ID` at cols `01–08`, `TRIP-ID` at cols `21–28`, duration `29–33`:
     ```text
     DRV71653            TR00000201850                                               
     ```
2. **Sanitization:** `SORTF1.jcl` sorts `FILE1` ascending by `(13,8,CH,A)` with `SUM FIELDS=NONE`; `DEDUPF2.rexx` deduplicates `FILE2` using associative stem lookups and Lomuto QuickSort.
3. **Balance-Line Merge & Fraud Check (`RIDEANLZ.cbl`):** Matches keys in a single $O(N+M)$ pass with `HIGH-VALUES` sentinels:
   - $\text{Implied Speed} = \frac{9.61 \times 60}{18.50} = \mathbf{31.17\text{ MPH}} \le 85.0\text{ MPH}$ → **Clean** → written to `FILE3-MASTER-LEDGER` (`01–08`: `TRIP-ID`, matching VSAM `KEYS(8 0)`).
   - Trips with speed $> 85.0\text{ MPH}$ (e.g., `759.64 MPH`) or fare $< \$5.00$ over $> 10.0\text{ mi}$ divert to `FILE4-FRAUD-REPORT` and are excluded from revenue and zone tallies.
4. **Indexing, Surge & Off-Host Analytics:** Valid records load into `Z73984.RIDE.FILE3.VSAM` (`VSAMREAD.cbl`), `SURGEPRC.rexx` scores pickup surge multipliers (`1.00x`, `1.35x`, `2.00x`), and FastAPI streams the datasets directly to the React 19 UI and Gemini AI engine.

---

## 7. Troubleshooting / Help

- **Port `8000` or `5173` already in use:** Stop earlier Python/Node processes or specify alternate ports (`uvicorn main:app --port 8001` / `vite --port 5174`).
- **Testing Custom File Upload in the UI:** Click **Ingest Data** in the header and upload any pair of `.ps` datasets from `DataPreprocessing/` (for example, `FILE1_TRIP_DATA_X.ps` and `FILE2_DRIVER_DATA_X.ps` for the 150-unique-record test suite, or `FILE1_TRIP_DATA_C.ps` / `FILE2_DRIVER_DATA_C.ps` for fraud stress testing).
- **Gemini AI API key expired or offline:** `backend/ai_service.py` automatically falls back to its built-in deterministic analytical engine so the **AI Fleet Intelligence** tab continues working without interruption. To supply a fresh key, set `GEMINI_API_KEY=<your_key>` in a `.env` file at the repo root.
- **Note on Split Ratio Configuration:** Baseline `COBOL/RIDEANLZ.cbl` and `DataPreprocessing/test_rideanlz.py` verify a **75/25** payout/commission split, whereas the live web pipeline (`DataPreprocessing/process_data.py`, `datastore.py`, `COBOL/VSAMREAD.cbl`) computes an **80/20** driver/platform split.

---

## 8. License
This project is open-source and available under the terms of the [LICENSE](LICENSE) file.
