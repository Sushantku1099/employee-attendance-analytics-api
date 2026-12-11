<h1 align="center">
  <img src="docs/showcase/cover.png" alt="Employee Attendance &amp; Analytics API — FastAPI and MongoDB" width="100%">
</h1>

<h3 align="center">From the first punch to the monthly attendance report</h3>

<p align="center">
  <a href="https://www.python.org/"><img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white"></a>
  <a href="https://fastapi.tiangolo.com/"><img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-REST%20API-009688?style=flat-square&amp;logo=fastapi&amp;logoColor=white"></a>
  <a href="https://www.mongodb.com/"><img alt="MongoDB 6.0 and 7" src="https://img.shields.io/badge/MongoDB-6.0%20%7C%207-47A248?style=flat-square&amp;logo=mongodb&amp;logoColor=white"></a>
  <a href="openapi.yaml"><img alt="OpenAPI 3.0.3 contract" src="https://img.shields.io/badge/OpenAPI-3.0.3-435C14?style=flat-square&amp;logo=openapiinitiative&amp;logoColor=white"></a>
  <a href="https://github.com/Sushantku1099/employee-attendance-analytics-api/actions/workflows/verify.yml"><img alt="Verify assignment workflow status" src="https://github.com/Sushantku1099/employee-attendance-analytics-api/actions/workflows/verify.yml/badge.svg?branch=main"></a>
</p>

<p align="center">
  <a href="#api-preview">API preview</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#api-reference">API reference</a> ·
  <a href="#design">Design</a> ·
  <a href="#verification">Verification</a>
</p>

Built for the HROne Software Engineer assignment, this REST API tracks employee attendance across overnight shifts, keeps an audit history for manual corrections, and computes four attendance reports in MongoDB.

| Shift-aware attendance | Corrections with history | MongoDB analytics |
| --- | --- | --- |
| Assign punches to IST shift dates and calculate late minutes, overtime, and half-days. | Recalculate derived fields and append the changes in the same atomic update. | Query employee summaries, department summaries, late rankings, and daily trends. |

## API preview

[![The running FastAPI Swagger UI with employee, attendance, analytics, and admin operations](docs/showcase/swagger-overview.jpg)](docs/showcase/swagger-overview.jpg)

*Swagger UI captured from the API running locally. The monthly report below comes from two attendance records for a synthetic employee.*

<details>
<summary><strong>See a live monthly-report response</strong></summary>

[![Swagger UI showing HTTP 200 for an employee monthly attendance report](docs/showcase/monthly-response.jpg)](docs/showcase/monthly-response.jpg)

</details>

## Quick start

Use Python 3.11+ and a running MongoDB 6.0+ instance. Set `MONGO_URI` to your server and `MONGO_DB` to the database you want to use.

```bash
git clone https://github.com/Sushantku1099/employee-attendance-analytics-api.git
cd employee-attendance-analytics-api
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
export MONGO_URI=mongodb://localhost:27017
export MONGO_DB=attendance_db
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

[Open Swagger UI](http://127.0.0.1:8000/docs) · [Check readiness](http://127.0.0.1:8000/health) · [View generated OpenAPI](http://127.0.0.1:8000/openapi.json)

Startup creates the indexes automatically. You can use a local `.env`, with shell environment variables taking precedence.

> [!WARNING]
> The API and test runner work without `sample_seed.py`. The seed script clears collection contents. Use it only against a disposable database.

<details>
<summary><strong>Try creating an employee and recording a punch</strong></summary>

These requests write to the database selected for local API use.

```bash
curl -X POST http://127.0.0.1:8000/employees \
  -H 'Content-Type: application/json' \
  -d '{
    "emp_code": "EMP7001",
    "name": "Asha Rao",
    "email": "asha@example.com",
    "department": "Engineering",
    "joined_on": "2026-07-01"
  }'

curl -X POST http://127.0.0.1:8000/attendance/punch-in \
  -H 'Content-Type: application/json' \
  -d '{"emp_code": "EMP7001", "status": "PRESENT"}'
```

Omit `punched_at` to use the server clock. Explicit timestamps use integer epoch milliseconds. An explicit `null` returns `422`. Reusing an employee code returns `409`.

</details>

## API reference

The 12 operations and their request and response schemas are defined in the [OpenAPI contract](openapi.yaml).

| Area | Method and path | Result |
| --- | --- | --- |
| Readiness | `GET /health` | `200` when MongoDB responds, `503` otherwise |
| Employees | `POST /employees` | `201` · create an employee with a supplied code |
| Employees | `GET /employees` | `200` · filter by department and paginate by employee code |
| Attendance | `POST /attendance/punch-in` | `201` · start the attendance record for a shift date |
| Attendance | `POST /attendance/punch-out` | `200` · close the latest eligible record |
| Attendance | `GET /attendance` | `200` · filter by employee, dates, or status and paginate |
| Attendance | `PATCH /attendance/{emp_code}/{date}` | `200` · correct a record and append audit history |
| Analytics | `GET /analytics/employees/{emp_code}/monthly` | `200` · monthly attendance and working days for one employee |
| Analytics | `GET /analytics/departments/summary` | `200` · department headcount and monthly attendance |
| Analytics | `GET /analytics/leaderboard/late` | `200` · monthly late-minute rankings, with ties |
| Analytics | `GET /analytics/departments/{department}/trend` | `200` · daily attendance and a seven-day moving average |
| Admin | `GET /admin/explain/{endpoint}` | `200` · raw MongoDB `executionStats` for the selected query |

Where specified by the contract, missing resources return `404`, conflicts return `409`, and invalid inputs return `422`.

## Design

```mermaid
flowchart LR
    A["HTTP request"] --> B["FastAPI"]
    B --> C["Employee and attendance operations"]
    C --> D[("MongoDB")]
    B --> E["Analytics and explain"]
    E --> F["Shared query builders"]
    F --> D
```

- **Attendance dates and clock rules.** Calendar dates and shift calculations use IST. A punch before an overnight shift ends belongs to the previous attendance date. MongoDB stores UTC timestamps at whole-second precision.
- **Concurrent writes.** Unique indexes enforce one employee code and one record per employee per shift date. Punch-out and correction match the record read earlier, so a stale update returns `409`. A repeat punch-out returns `409` when the latest eligible record is already closed.
- **Audit history.** A manual correction saves the recalculated fields and adds one history entry with the values that changed.
- **Reports and explain.** Employees with zero logs still count toward eligible headcount. The daily trend includes weekends and dates without records. Reports and explain share filters, sorting, pagination, and index hints through the same query builders.

<details>
<summary><strong>Business rules and edge cases</strong></summary>

| Rule | Behavior |
| --- | --- |
| Late grace | Exactly 10 minutes is allowed. For a 09:30 shift, a punch at 09:40:01 records 10 late minutes. |
| Overtime | Count whole minutes past shift end once the delay reaches 30 minutes. |
| Half day | Rounded work hours below 4.50 count as half a present day. |
| Rounding | Half-up to two decimal places for report values and four for rates. |
| Working days | Monday–Friday, adjusted for joining date. Weekend records can contribute late and overtime totals. |
| Leaderboard | Competition ranking uses ranks such as `1, 2, 2, 4`. A tie at the rank limit can return extra rows. |
| Pagination | Pages start at 1. Page size defaults to 20 and caps at 100. The total counts records matching the filters. |

</details>

[Application source](app/main.py) · [Design decisions](DECISIONS.md) · [Data model](DATA_MODEL.md)

## Verification

The [10 October 2026 main-push workflow run](https://github.com/Sushantku1099/employee-attendance-analytics-api/actions/runs/38029819710) verified commit [`8ba3aa7`](https://github.com/Sushantku1099/employee-attendance-analytics-api/commit/8ba3aa74a25b5350b13eb7e284f637fa95788a79).

| Check | Observed result |
| --- | --- |
| Python 3.11.17 with MongoDB 6.0.28 and 7.0.43 | **67 unittest tests and 38 helper checks passed per CI job** |
| Seven `executionStats` plans on **100,000 synthetic attendance logs** | Zero root or lookup collection scans in the tested plans |
| Six parallel punch-outs for one record | One `200` and five `409` responses |
| Served OpenAPI compared with the supplied contract | Zero normalized structural differences across the fields compared |

Both jobs also checked startup and indexes, analytics on an empty database, and the repeat punch-out behavior when an older shift is still open. [Detailed verification and scope](REVIEW.md#current-verified-baseline)

### Run the isolated suite

Install the requirements, start Docker, and pull the image you intend to test. The runner starts a disposable MongoDB container and API on a loopback port, overrides inherited database settings, and cleans up its own resources.

```bash
docker pull mongo:7
python -B verify_phase3.py
```

For the same suite on MongoDB 6, pull `mongo:6.0` and run `python -B verify_phase3.py --mongo-image mongo:6.0`. [Runner](verify_phase3.py) · [CI workflow](.github/workflows/verify.yml)

<details>
<summary><strong>Database-free checks</strong></summary>

```bash
python -B static_helper_tests.py
python -B openapi_tests.py
python -B openapi_contract_tests.py
python -B phase2_unit_tests.py
python -B phase3_schema_tests.py
```

</details>

## Repository guide

| File | Purpose |
| --- | --- |
| [`PROBLEM_STATEMENT.docx`](PROBLEM_STATEMENT.docx) | Assignment instructions and submission requirements |
| [`openapi.yaml`](openapi.yaml) | HTTP contract and business rules R1–R10 |
| [`DATA_MODEL.md`](DATA_MODEL.md) · [`sample_data/`](sample_data/) | Supplied data model and sample documents |
| [`app/main.py`](app/main.py) | FastAPI routes, database operations, and aggregation pipelines |
| [`DECISIONS.md`](DECISIONS.md) · [`REVIEW.md`](REVIEW.md) | Walkthrough notes and verification history |

<details>
<summary><strong>Verification scope and limitations</strong></summary>

- Dependency versions use lower bounds and MongoDB image tags are mutable.
- `/health` maps database connectivity failures to `503`. Other operations may surface connectivity failures differently.
- The schema comparator handles acyclic local references. External references, reference cycles, and standalone comparison of unused components are outside its scope.
- The recorded runs cover the documented fixtures. Hidden grader inputs, long-history stress, and cold index creation on 100,000 preseeded logs remain unverified.

</details>
