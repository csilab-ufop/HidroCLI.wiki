# Client Models

ORM models for the local client database. It stores ANA API credentials and tokens plus the persistent job queue used to synchronize the Hidro database.

## Contents

**Authentication**

- [Credentials](#credentials)
- [Token](#token)

**Job queue**

- [HidroJob (shared fields)](#hidrojob-shared-fields)
- [BaseJobs](#basejobs)
- [StationJobs](#stationjobs)
- [SeriesJobs](#seriesjobs)
- [JobRecords](#jobrecords)

## Authentication

### Credentials

*Model: `Credentials`*

ANA API credentials used to request access tokens.

| Field | Type | Description |
| :--- | :--- | :--- |
| `RegistroID` | `int` | Unique record identifier. |
| `ID` | `str` | ANA API username or client identifier. |
| `Password` | `str` | ANA API password. |

### Token

*Model: `Token`*

Cached access token and expiration; reused while valid.

| Field | Type | Description |
| :--- | :--- | :--- |
| `RegistroID` | `int` | Unique record identifier. |
| `CredentialID` | `int` | Foreign key to the credentials used to obtain the token. |
| `Token` | `str` | ANA API access token. |
| `Expires` | `datetime` | Token expiration time. |

## Job queue

### HidroJob (shared fields)

*Model: `HidroJob`*

Shared fields for every persistent job-queue entry.

| Field | Type | Description |
| :--- | :--- | :--- |
| `ID` | `int` | Unique job identifier. |
| `HidroTable` | `str` | Target Hidro table and job name. |
| `Status` | `int` | Job status.<br>1 - Pending.<br>2 - Failed.<br>3 - Invalid.<br>4 - Corrupted.<br>5 - Completed. |

### BaseJobs

*Model: `BaseJobs`*

Jobs that refresh reference resources. Includes the shared `HidroJob` fields.

| Field | Type | Description |
| :--- | :--- | :--- |
| `LastCheck` | `datetime` | Last successful job check. |

### StationJobs

*Model: `StationJobs`*

Jobs that refresh station inventory for one state. Includes the shared `HidroJob` fields.

| Field | Type | Description |
| :--- | :--- | :--- |
| `UF` | `str` | State abbreviation used in the API filter. |
| `LastCheck` | `datetime` | Last successful job check. |

### SeriesJobs

*Model: `SeriesJobs`*

Jobs that request a station time-series window. Includes the shared `HidroJob` fields.

| Field | Type | Description |
| :--- | :--- | :--- |
| `StationID` | `int` | Station code whose data will be requested. |
| `FromDate` | `datetime` | Start of the requested data window. |
| `ToDate` | `datetime` | End of the requested data window. |
| `Retries` | `int` | Number of failed attempts; job filters stop after 3. |

### JobRecords

*Model: `JobRecords`*

Maps each written Hidro data row to the latest job that produced it.

| Field | Type | Description |
| :--- | :--- | :--- |
| `RegistroID` | `int` | Unique mapping identifier. |
| `JobID` | `int` | Identifier of the job in ``JobName``'s job table. |
| `JobName` | `str` | Job name, used to resolve BaseJobs, StationJobs or SeriesJobs. |
| `DataTable` | `str` | Hidro table that contains the returned data. |
| `DataID` | `int` | Local RegistroID of the returned row. |
| `DataIns` | `datetime` | Date the mapping was first created. |
| `DataAlt` | `datetime` | Date the mapping last changed to another job. |

---

*Generated from `hidrocli/models/client.py` by `hidro-docs`.*
