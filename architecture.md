# Application Architecture

HidroCLI is a two-database ETL: it plans work in the client database, fetches ANA
payloads (live or from the `json/` cache), and writes normalized rows to the
Hidro database.

## Runtime flow

```mermaid
flowchart TD
    CLI["CLI<br/>hidrocli/__main__.py"] --> CONFIG["Config<br/>hidrocli/config.py"]
    CONFIG --> SETUP["Database setup<br/>Alembic migrations"]
    SETUP --> JOBS["Job runner<br/>base / series / telemetry"]
    JOBS -->|"token + requests"| ANA["ANA Hidro WebServices<br/>live API or json/ cache"]
    ANA -->|"items"| JOBS
    JOBS -->|"normalize + validate"| QUEUE["Write queue"]
    QUEUE --> WRITER["Single writer thread<br/>db_writer"]
    WRITER --> HIDRO[("Hidro DB")]
    WRITER --> CLIENT[("Client DB")]
```

The client database also stores credentials, cached tokens, the persistent job
queues, and `JobRecords` provenance. The Hidro database stores the normalized
reference and time-series data.

## Job lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING
    [*] --> CORRUPTED: invalid planning dates
    PENDING --> COMPLETED: rows written
    PENDING --> EMPTY: success, no items
    PENDING --> FAILED: validation or request error
    PENDING --> INVALID: 417 SQLGrammarException
    PENDING --> PENDING: timeout / 429 / 5xx / auth
    FAILED --> PENDING: retry
    COMPLETED --> PENDING: stale series window
    EMPTY --> PENDING: stale series window
    COMPLETED --> [*]
    EMPTY --> [*]
    INVALID --> [*]
    CORRUPTED --> [*]
```

`FAILED` jobs are retried on later runs while `Retries` is below the limit.
`EMPTY` means the API succeeded but returned no items. `INVALID` and `CORRUPTED`
are terminal planning/response failures.

## Module dependency map

Generated from internal imports in `hidrocli/` and `hidro_orm/`; external
packages and Alembic migrations are omitted.

```mermaid
flowchart LR
    m_hidro_orm["hidro_orm"]
    m_hidro_orm_cli["hidro_orm.cli"]
    m_hidro_orm_runner["hidro_orm.runner"]
    m_hidro_orm_schema["hidro_orm.schema"]
    m_hidrocli___main__["hidrocli.__main__"]
    m_hidrocli_config["hidrocli.config"]
    m_hidrocli_database["hidrocli.database"]
    m_hidrocli_database_client["hidrocli.database.client"]
    m_hidrocli_database_hidro["hidrocli.database.hidro"]
    m_hidrocli_jobs["hidrocli.jobs"]
    m_hidrocli_jobs_runner["hidrocli.jobs.runner"]
    m_hidrocli_models_client["hidrocli.models.client"]
    m_hidrocli_models_hidro["hidrocli.models.hidro"]
    m_hidrocli_webservices["hidrocli.webservices"]
    hidro_orm --> hidro_orm.schema
    hidro_orm.cli --> hidro_orm
    hidro_orm.cli --> hidro_orm.schema
    hidro_orm.runner --> hidro_orm.schema
    hidro_orm.schema --> hidrocli.models.client
    hidro_orm.schema --> hidrocli.models.hidro
    hidrocli.__main__ --> hidro_orm.runner
    hidrocli.__main__ --> hidrocli.config
    hidrocli.__main__ --> hidrocli.jobs.runner
    hidrocli.config --> hidrocli.database
    hidrocli.config --> hidrocli.database.client
    hidrocli.config --> hidrocli.jobs
    hidrocli.config --> hidrocli.models.client
    hidrocli.database --> hidro_orm.runner
    hidrocli.database --> hidrocli.database.client
    hidrocli.database --> hidrocli.database.hidro
    hidrocli.database --> hidrocli.models.client
    hidrocli.database --> hidrocli.models.hidro
    hidrocli.database.client --> hidrocli.database
    hidrocli.database.client --> hidrocli.models.client
    hidrocli.database.hidro --> hidrocli.database
    hidrocli.database.hidro --> hidrocli.models.hidro
    hidrocli.jobs --> hidrocli.database
    hidrocli.jobs.runner --> hidrocli.config
    hidrocli.jobs.runner --> hidrocli.database
    hidrocli.jobs.runner --> hidrocli.database.client
    hidrocli.jobs.runner --> hidrocli.database.hidro
    hidrocli.jobs.runner --> hidrocli.jobs
    hidrocli.jobs.runner --> hidrocli.webservices
```

`hidrocli_docs` is build tooling; it reads the source and wiki, and is not part
of the runtime path.

## Client database relationships

Real foreign keys from SQLAlchemy metadata plus conceptual `JobRecords` links.
Only `Token.CredentialID` is database-enforced; `JobRecords.JobID` is a loose
reference to one of the four job tables.

```mermaid
erDiagram
    BaseJobs ||--o{ JobRecords : "produces"
    Credentials ||--o{ Token : "references"
    SeriesJobs ||--o{ JobRecords : "produces"
    StationJobs ||--o{ JobRecords : "produces"
    TelemetryJobs ||--o{ JobRecords : "produces"
```

## Job statuses

| Value | Status | Meaning |
| :--- | :--- | :--- |
| `1` | `PENDING` | Waiting to be requested. |
| `2` | `FAILED` | Request, validation, or write failure; retried while below the retry limit. |
| `3` | `INVALID` | The API rejected the request; terminal. |
| `4` | `CORRUPTED` | Invalid planning dates; terminal. |
| `5` | `COMPLETED` | Rows were written successfully. |
| `6` | `EMPTY` | The API succeeded but returned no items. |

## Storage layout

| Location | Contents |
| :--- | :--- |
| Hidro DB | Normalized reference and time-series tables. |
| Client DB | Credentials, token, base/station/series/telemetry job queues, and `JobRecords`. |
| `json/` | Raw ANA payload cache, optionally read with `--read-json` and written with `--save-json`. |
| `db/` | Default local database paths. |

---

*Generated from `hidrocli_docs/docs.py` by `hidro-docs`.*
