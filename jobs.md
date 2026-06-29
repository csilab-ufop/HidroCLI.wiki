<a id="jobs"></a>

# jobs

Provides routines to request and sync data on database.


---

<a id="jobs.JobConfig"></a>

## JobConfig Objects

```python
class JobConfig()
```


---

<a id="jobs.JobConfig.Base"></a>

## Base Objects

```python
class Base(StrEnum)
```

Enum to hold basic resources data that does not require Threads.


---

<a id="jobs.JobConfig.Serial"></a>

## Serial Objects

```python
class Serial(StrEnum)
```

Enum to hold Hidro Jobs that will run with threads.


---

<a id="jobs.JobStatus"></a>

## JobStatus Objects

```python
class JobStatus(Enum)
```

Enum to control job status.

<a id="jobs.JobStatus.PENDING"></a>


---

#### PENDING

Job is queued and waiting to be processed.

<a id="jobs.JobStatus.FAILED"></a>


---

#### FAILED

Job request failed.

<a id="jobs.JobStatus.INVALID"></a>


---

#### INVALID

Job request returned item had incorrect fields.

<a id="jobs.JobStatus.CORRUPTED"></a>


---

#### CORRUPTED

Job with incorrect start date.

<a id="jobs.JobStatus.COMPLETED"></a>


---

#### COMPLETED

Job successfully completed.

<a id="jobs.JobStatus.get_label"></a>


---

#### get\_label

```python
def get_label() -> str
```

**Returns**:

a string label for each status.


---

<a id="jobs.SerieStationData"></a>

## SerieStationData Objects

```python
@dataclass
class SerieStationData()
```

Data class to receive Series Job data when starting a job.

<a id="jobs.SerieStationData.station_code"></a>


---

#### station\_code

Station code which data will be requested.

<a id="jobs.SerieStationData.start_date"></a>


---

#### start\_date

Start date which data will be requested

<a id="jobs.SerieStationData.end_date"></a>


---

#### end\_date

End date which data will be requested

<a id="jobs.get_token"></a>


---

#### get\_token

```python
def get_token() -> Token.Token
```

Authenticate and return access token.

**Returns**:

Valid token for requesition

<a id="jobs.check_base_job"></a>


---

#### check\_base\_job

```python
def check_base_job(job: JobConfig.Base) -> None
```

Checks each HidroJob and request/update them.

**Arguments**:

- `job`: Current Job to check, insert and update.

**Returns**:

Nothing.

<a id="jobs.check_stations_jobs"></a>


---

#### check\_stations\_jobs

```python
def check_stations_jobs() -> None
```

Checks if there is Stations entries on database.
Request all national stations by UF if there isnt.

<a id="jobs.check_series_job"></a>


---

#### check\_series\_job

```python
def check_series_job(job_config: JobConfig) -> None
```

Checks an JobConfig.
Create jobs if there is no entries and start pending jobs requisition.

<a id="jobs.create_series_jobs"></a>


---

#### create\_series\_jobs

```python
def create_series_jobs(stations_data: List[SerieStationData],
                       job_config: JobConfig) -> None
```

Creates Series Jobs for each SerieStationData received for a given JobConfig.
Preprocess all years from "Start Date" to "End Date" that will become a job request.

<a id="jobs.trigger_job"></a>


---

#### trigger\_job

```python
def trigger_job(job_config: JobConfig) -> None
```

Triggers an Thread Worker for each pending or falied job entrie in DB for a given JobConfig.

<a id="jobs.handle_job"></a>


---

#### handle\_job

```python
def handle_job(job: HidroJob, job_config: JobConfig) -> None
```

Request data of an HidroJob.
Validate data on success return, and convert to ORM model before writing on Queue.

<a id="jobs.db_writer"></a>


---

#### db\_writer

```python
def db_writer() -> None
```

Single Writer Thread running during an Job.
Consumes an Queue writen by each worker and write data in batches.

<a id="jobs.write_data"></a>


---

#### write\_data

```python
def write_data(job_config: JobConfig, jobs: List[HidroJob],
               hidro_data: dict) -> float
```

Insert data into DB and update the jobs as well.

<a id="jobs.validate_data"></a>


---

#### validate\_data

```python
def validate_data(job_config: JobConfig, items: dict,
                  job: HidroJob) -> (HidroJob, dict)
```

Validate returned data by the API.

<a id="jobs.data_to_model_orm"></a>


---

#### data\_to\_model\_orm

```python
def data_to_model_orm(job_config: JobConfig, hidro_data: dict)
```

Convert returned data by the API into the correspondent ORM Model of the job.

