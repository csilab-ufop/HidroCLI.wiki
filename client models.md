# Client Models

ORM models for the local client database. It stores ANA API credentials and tokens plus the persistent job queue used to synchronize the Hidro database.

Each model is documented on its own page.

## Relationships

```mermaid
erDiagram
    BaseJobs ||--o{ JobRecords : "produces"
    Credentials ||--o{ Token : "references"
    SeriesJobs ||--o{ JobRecords : "produces"
    StationJobs ||--o{ JobRecords : "produces"
    TelemetryJobs ||--o{ JobRecords : "produces"
```

Only `Token.CredentialID` is database-enforced; `JobRecords.JobID` is a loose reference to one of the four job tables.

## Contents

**Authentication**

- [Credentials](client-model-credentials.md)
- [Token](client-model-token.md)

**Job queue**

- [HidroJob (shared fields)](client-model-hidrojob.md)
- [BaseJobs](client-model-basejobs.md)
- [StationJobs](client-model-stationjobs.md)
- [SeriesJobs](client-model-seriesjobs.md)
- [TelemetryJobs](client-model-telemetryjobs.md)
- [JobRecords](client-model-jobrecords.md)

---

*Generated from `hidrocli/models/client.py` by `hidro-docs`.*
