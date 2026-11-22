<a id="jobs"></a>

# Jobs

HidroCLI job registry: the single source of job-level metadata.

Each entry describes the job kind, how repeated payload items are collapsed
(``dedup``), the date field used to filter a window, and the series validation
spec. The ORM side (model, job-queue model, upsert identity, station period) is
provided by ``hidrocli.database``; ``jobs`` only receives it.


---

<a id="jobs.DedupMode"></a>

## DedupMode Objects

```python
class DedupMode(StrEnum)
```

Strategy used to compute a deduplication key.

<a id="jobs.DedupMode.TUPLE"></a>


---

#### TUPLE

hash the values of ``keys``, coercing any named in ``stringify`` to ``str`` first.

<a id="jobs.DedupMode.WHOLE"></a>


---

#### WHOLE

hash the entire item (ignoring private ``_`` keys).

<a id="jobs.DedupMode.SINGLE"></a>


---

#### SINGLE

hash ``keys[0]``, skipping items where it is missing.


---

<a id="jobs.Dedup"></a>

## Dedup Objects

```python
class Dedup(NamedTuple)
```

How repeated payload items are collapsed before writing.

<a id="jobs.get_date_key"></a>


---

#### get_date_key

```python
def get_date_key(name: str)
```

Return the date attribute for a job (``None`` when it has no date).

<a id="jobs.get_dedup"></a>


---

#### get_dedup

```python
def get_dedup(name: str)
```

Return the deduplication spec for a series job.

<a id="jobs.expected_keys"></a>


---

#### expected_keys

```python
def expected_keys(name: str)
```

Return ``(optional_keys, expected_keys)`` for a series job.

<a id="jobs.series_job_names"></a>


---

#### series_job_names

```python
def series_job_names()
```

Return the series job names.

<a id="jobs.runner"></a>

# jobs.runner

Provides routines to request and sync data on database.

<a id="jobs.runner.MAX_WORKERS"></a>


---

#### MAX_WORKERS

Maximum number of worker threads used for parallel requests.

<a id="jobs.runner.BATCH_SIZE"></a>


---

#### BATCH_SIZE

Number of accumulated records or jobs that triggers a database write.

<a id="jobs.runner.SKIP_SERIES_JOBS"></a>


---

#### SKIP_SERIES_JOBS

Skip every series job when true.

<a id="jobs.runner.SKIP_FOR"></a>


---

#### SKIP_FOR

Series jobs to skip, by name.

<a id="jobs.runner.RUN_FOR"></a>


---

#### RUN_FOR

Series jobs to run; empty means every job not skipped.

<a id="jobs.runner.STATIONS"></a>


---

#### STATIONS

Station codes used to restrict series jobs; empty means every station.

<a id="jobs.runner.FILTER"></a>


---

#### FILTER

Date field used to filter ANA series requests.

<a id="jobs.runner.INITIAL_DATE"></a>


---

#### INITIAL_DATE

Optional initial date override for series jobs.

<a id="jobs.runner.FINAL_DATE"></a>


---

#### FINAL_DATE

Optional final date override for series jobs.

<a id="jobs.runner.SAVE_JSON"></a>


---

#### SAVE_JSON

Save raw API responses as JSON files.

<a id="jobs.runner.READ_JSON"></a>


---

#### READ_JSON

Reuse cached JSON responses instead of requesting the API.

<a id="jobs.runner.JSON_DIR"></a>


---

#### JSON_DIR

Directory used for cached JSON payloads.

<a id="jobs.runner.TRACE_RECORDS"></a>


---

#### TRACE_RECORDS

Save JobRecords provenance for each written data row.

<a id="jobs.runner.JOB_CHUNK_SIZE"></a>


---

#### JOB_CHUNK_SIZE

Minimum number of jobs to accumulate before one bulk insert.


---

<a id="jobs.runner.JobConfig"></a>

## JobConfig Objects

```python
class JobConfig()
```

Job name groups and status.


---

<a id="jobs.runner.QueueData"></a>

## QueueData Objects

```python
class QueueData(NamedTuple)
```

Interface data expected by the writer thread.

<a id="jobs.runner.get_token"></a>


---

#### get_token

```python
def get_token() -> Token.Token
```

Authenticate and return access token.

**Returns**:

Valid token for requesition

<a id="jobs.runner.check_base_job"></a>


---

#### check_base_job

```python
def check_base_job(job_config: JobConfig.Base) -> None
```

Checks each HidroJob and request/update them.

**Arguments**:

- `job`: Current Job to check, insert and update.

**Returns**:

Nothing.

<a id="jobs.runner.check_series_job"></a>


---

#### check_series_job

```python
def check_series_job(job_config: JobConfig) -> None
```

Checks an JobConfig.
Create missing station jobs and start pending jobs requisition.

<a id="jobs.runner.trigger_series_jobs"></a>


---

#### trigger_series_jobs

```python
def trigger_series_jobs(job_config: JobConfig) -> None
```

Trigger pending and failed jobs, retrying within the same run.

<a id="jobs.runner.create_series_jobs"></a>


---

#### create_series_jobs

```python
def create_series_jobs(stations_data: List, job_config: JobConfig) -> None
```

Creates Series Jobs for each station received for a given JobConfig.
Preprocess all years from "Start Date" to "End Date" that will become a job request.
Jobs are written in bounded chunks to keep memory flat.

<a id="jobs.runner.process_period"></a>


---

#### process_period

```python
def process_period(station_code, start_date, end_date, job_config)
```

Creates Series Jobs for each SerieStationData received for a given JobConfig.
Preprocess all years from "Start Date" to "End Date" that will become a job request.

<a id="jobs.runner.update_series_job_windows"></a>


---

#### update_series_job_windows

```python
def update_series_job_windows(job_config: JobConfig, stations_data) -> None
```

Reconcile existing series jobs with the requested station windows.

Jobs whose dates already match a desired yearly window are kept
untouched. When a window changed, an overlapping job is reused and its
dates are updated; if no overlap exists, a new job is inserted. Jobs
outside the requested interval are kept but are not queued for this run
(see :func:`create_job_filters`).

<a id="jobs.runner.trigger_job"></a>


---

#### trigger_job

```python
def trigger_job(job_config: JobConfig, filters) -> None
```

Triggers an Thread Worker for each pending or falied job entrie in DB for a given JobConfig.

Jobs are streamed in pages and only a bounded number of futures is kept in
flight. The queue is bounded so slow writes apply backpressure to workers.

<a id="jobs.runner.handle_job_request"></a>


---

#### handle_job_request

```python
def handle_job_request(job: HidroJob, job_config: JobConfig) -> None
```

Request data of an HidroJob.
Validate data on success return, and convert to ORM model before writing on Queue.

<a id="jobs.runner.db_writer"></a>


---

#### db_writer

```python
def db_writer() -> None
```

Single Writer Thread running during an Job.
Consumes an Queue writen by each worker and write data in batches.

<a id="jobs.runner.write_data"></a>


---

#### write_data

```python
def write_data(job_config: JobConfig, jobs: List[HidroJob], items) -> float
```

Insert data into DB and update the jobs as well.

<a id="jobs.runner.validate_series_items"></a>


---

#### validate_series_items

```python
def validate_series_items(job, job_config: JobConfig, items)
```

Validate if returned data by the API has the expected keys.

<a id="jobs.runner.validate_series_items_date"></a>


---

#### validate_series_items_date

```python
def validate_series_items_date(job, job_config: JobConfig, items)
```

Validate if returned data by the API has the expected date interval.

<a id="jobs.runner.filter_repeated_series_items"></a>


---

#### filter_repeated_series_items

```python
def filter_repeated_series_items(job_config: JobConfig, items)
```

Filter repeated items before writing on database.

<a id="jobs.runner.convert_json_items"></a>


---

#### convert_json_items

```python
def convert_json_items(job_config, items)
```

Coerce string values to Python types (keeps the raw ANA keys).

