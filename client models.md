# Client Models

ORM models for the local client database. It stores ANA API credentials and tokens plus the persistent job queue used to synchronize the Hidro database.

Each model is documented on its own page.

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
