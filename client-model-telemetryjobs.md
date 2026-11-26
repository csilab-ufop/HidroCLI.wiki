# TelemetryJobs

[← Client Models](client-models)

*Model: `TelemetryJobs`*

Jobs that request one telemetric station search window. Includes the shared `HidroJob` fields.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `StationID` | `int` | — | NOT NULL | Station code whose data will be requested. |
| `Date` | `datetime` | — | NOT NULL | Data de Busca date for the request. |
| `Range` | `str` | — | NOT NULL | ANA range token, for example DIAS_30 or MINUTO_5. |
| `Retries` | `int` | — | — | Number of failed attempts; job filters stop after 3. |


[← Client Models](client-models)
