# SeriesJobs

[← Client Models](client-models)

*Model: `SeriesJobs`*

Jobs that request a station time-series window. Includes the shared `HidroJob` fields.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `StationID` | `int` | — | NOT NULL | Station code whose data will be requested. |
| `FromDate` | `datetime` | — | NOT NULL | Start of the requested data window. |
| `ToDate` | `datetime` | — | NOT NULL | End of the requested data window. |
| `Retries` | `int` | — | — | Number of failed attempts; job filters stop after 3. |


[← Client Models](client-models)
