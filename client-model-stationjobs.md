# StationJobs

[← Client Models](client-models)

*Model: `StationJobs`*

Jobs that refresh station inventory for one state. Includes the shared `HidroJob` fields.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `UF` | `str` | — | NOT NULL | State abbreviation used in the API filter. |
| `LastCheck` | `datetime` | — | — | Last successful job check. |


[← Client Models](client-models)
