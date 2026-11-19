<a id="jobs"></a>

# jobs

Provides routines to request and sync data on database.

<a id="jobs.JOB_CHUNK_SIZE"></a>


---

#### JOB\_CHUNK\_SIZE

Minimum number of jobs to accumulate before one bulk insert.


---

<a id="jobs.JobConfig"></a>

## JobConfig Objects

```python
class JobConfig()
```

Hold basic config data for jobs.


---

<a id="jobs.JobConfig.Base"></a>

## Base Objects

```python
class Base(StrEnum)
```

Enum to hold basic resources data that does not require Threads.


---

<a id="jobs.JobConfig.Series"></a>

## Series Objects

```python
class Series(StrEnum)
```

Enum to hold Hidro Jobs that will run with threads.


---

<a id="jobs.JobConfig.Status"></a>

## Status Objects

```python
class Status(Enum)
```

Enum to hold the result status of a job.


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


---

<a id="jobs.QueueData"></a>

## QueueData Objects

```python
@dataclass
class QueueData()
```

Data class to hold expected interface data by writer thread.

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
def check_base_job(job_config: JobConfig.Base) -> None
```

Checks each HidroJob and request/update them.

**Arguments**:

- `job`: Current Job to check, insert and update.

**Returns**:

Nothing.

<a id="jobs.check_series_job"></a>


---

#### check\_series\_job

```python
def check_series_job(job_config: JobConfig) -> None
```

Checks an JobConfig.
Create missing station jobs and start pending jobs requisition.

<a id="jobs.trigger_series_jobs"></a>


---

#### trigger\_series\_jobs

```python
def trigger_series_jobs(job_config: JobConfig) -> None
```

Trigger pending and failed jobs, retrying within the same run.

<a id="jobs.create_series_jobs"></a>


---

#### create\_series\_jobs

```python
def create_series_jobs(stations_data: List[SerieStationData],
                       job_config: JobConfig) -> None
```

Creates Series Jobs for each SerieStationData received for a given JobConfig.
Preprocess all years from "Start Date" to "End Date" that will become a job request.
Jobs are written in bounded chunks to keep memory flat.

<a id="jobs.process_period"></a>


---

#### process\_period

```python
def process_period(station_code, start_date, end_date, job_config)
```

Creates Series Jobs for each SerieStationData received for a given JobConfig.
Preprocess all years from "Start Date" to "End Date" that will become a job request.

<a id="jobs.trigger_job"></a>


---

#### trigger\_job

```python
def trigger_job(job_config: JobConfig, filters) -> None
```

Triggers an Thread Worker for each pending or falied job entrie in DB for a given JobConfig.

Jobs are streamed in pages and only a bounded number of futures is kept in
flight. The queue is bounded so slow writes apply backpressure to workers.

<a id="jobs.handle_job_request"></a>


---

#### handle\_job\_request

```python
def handle_job_request(job: HidroJob, job_config: JobConfig) -> None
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
def write_data(job_config: JobConfig, jobs: List[HidroJob], items) -> float
```

Insert data into DB and update the jobs as well.

<a id="jobs.validate_series_items"></a>


---

#### validate\_series\_items

```python
def validate_series_items(job, job_config: JobConfig, items)
```

Validate if returned data by the API has the expected lenght and keys.

<a id="jobs.validate_series_items_date"></a>


---

#### validate\_series\_items\_date

```python
def validate_series_items_date(job, job_config: JobConfig, items)
```

Validate if returned data by the API has the expected date interval.

<a id="jobs.filter_repeated_series_items"></a>


---

#### filter\_repeated\_series\_items

```python
def filter_repeated_series_items(job_config: JobConfig, items)
```

Filter repeated items before writing on database.

<a id="jobs.convert_json_items"></a>


---

#### convert\_json\_items

```python
def convert_json_items(job_config, items)
```

Convert returned data by API to python types.

