# JobRecords

[← Client Models](client-models)

*Model: `JobRecords`*

Maps each written Hidro data row to the latest job that produced it.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `RegistroID` | `int` | — | PK | Unique mapping identifier. |
| `JobID` | `int` | — | NOT NULL | Identifier of the job in `JobName`'s job table. |
| `JobName` | `str` | — | NOT NULL | Job name, used to resolve BaseJobs, StationJobs or SeriesJobs. |
| `DataTable` | `str` | — | NOT NULL | Hidro table that contains the returned data. |
| `DataID` | `int` | — | NOT NULL | Local RegistroID of the returned row. |
| `DataIns` | `datetime` | — | — | Date the mapping was first created. |
| `DataAlt` | `datetime` | — | — | Date the mapping last changed to another job. |


[← Client Models](client-models)
