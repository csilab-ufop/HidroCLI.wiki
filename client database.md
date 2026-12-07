<a id="database.client"></a>

# Client Database

<a id="database.client.JOB_RECORD_CHUNK"></a>


---

#### JOB_RECORD_CHUNK

Maximum mapping rows written by one SQLite upsert statement.

<a id="database.client.count_client"></a>


---

#### count_client

```python
def count_client(model: ClientBase)
```

Counts a given Model in Client Database.

<a id="database.client.insert_credentials"></a>


---

#### insert_credentials

```python
def insert_credentials(user_id, password)
```

Insert an Credentials model entrie in Client Database.

<a id="database.client.get_credentials"></a>


---

#### get_credentials

```python
def get_credentials() -> Credentials
```

Gets the first registered Credential on Client Database and returns it.

<a id="database.client.get_token_model"></a>


---

#### get_token_model

```python
def get_token_model() -> Token
```

Returns the first found Token on Client Database

<a id="database.client.add_token"></a>


---

#### add_token

```python
def add_token(client_id, token, expires)
```

Add an Token to Client Database

<a id="database.client.update_token"></a>


---

#### update_token

```python
def update_token(RegistroID, new_token, new_expires)
```

Updates an Token on Client Database

<a id="database.client.upsert_job_records"></a>


---

#### upsert_job_records

```python
def upsert_job_records(records: List[dict]) -> int
```

Insert or refresh the data-row mappings produced by jobs.

The unique key is ``(DataTable, DataID)``. Re-running a job updates the
mapping to point at the latest job instead of creating a duplicate.
Records without a job identifier or data identifier are ignored.

<a id="database.client.get_job_model"></a>


---

#### get_job_model

```python
def get_job_model(name: str)
```

Return the Client job-queue model for a job name (from the registry).

<a id="database.client.create_job_filters"></a>


---

#### create_job_filters

```python
def create_job_filters(job_name: str,
                       status: List[int],
                       last_check: bool,
                       stations=[],
                       max_retries=False,
                       initial_date=None,
                       final_date=None) -> List[elements]
```

Build filters for a job table.

``initial_date`` and ``final_date`` restrict series jobs to windows fully
contained in the requested interval, so legacy jobs outside it are not
queued for the current run.

<a id="database.client.reset_jobs"></a>


---

#### reset_jobs

```python
def reset_jobs(job_name: str,
               values: dict,
               statuses=(),
               stations=(),
               initial_date=None,
               final_date=None) -> int
```

Update selected jobs, ignoring fields the job model does not have.

``statuses`` limits the update to rows with those status values. When it is
empty every row for the job type is eligible. Zero-valued retry counters
are skipped only for a retry-only reset, so requeueing invalid jobs still
clears counters that were already zero.

<a id="database.client.count_job"></a>


---

#### count_job

```python
def count_job(job_name: str, filters: List[elements]) -> int
```

Counts jobs registered in Client Database.

<a id="database.client.get_station_ids"></a>


---

#### get_station_ids

```python
def get_station_ids(job_name: str, stations=()) -> set
```

Return the station IDs that already have a job for ``job_name``.

<a id="database.client.get_job_windows"></a>


---

#### get_job_windows

```python
def get_job_windows(job_name: str, station_ids)
```

Return ``{(station, FromDate, ToDate)}`` for the given stations.

<a id="database.client.get_jobs_by_station"></a>


---

#### get_jobs_by_station

```python
def get_jobs_by_station(job_name: str, station_ids)
```

Return all jobs for the given stations, grouped by station ID.

<a id="database.client.get_telemetry_job_keys"></a>


---

#### get_telemetry_job_keys

```python
def get_telemetry_job_keys(job_name: str, station_ids)
```

Return ``{(StationID, date): (ID, Range)}`` for the given stations.

<a id="database.client.get_telemetry_job_bounds"></a>


---

#### get_telemetry_job_bounds

```python
def get_telemetry_job_bounds(job_name: str, station_ids)
```

Return ``{StationID: latest Date}`` for the given telemetry stations.

<a id="database.client.insert_jobs"></a>


---

#### insert_jobs

```python
def insert_jobs(jobs: List[HidroJob]) -> None
```

Insert a list of Jobs into Client Database.

<a id="database.client.update_jobs"></a>


---

#### update_jobs

```python
def update_jobs(jobs: List[HidroJob], job_name: str) -> None
```

Updates a list of Jobs.

<a id="database.client.iter_jobs"></a>


---

#### iter_jobs

```python
def iter_jobs(job_name: str,
              filters: List[elements],
              chunk_size: int = 1000,
              recent_first: bool = False)
```

Yield jobs in bounded keyset pages.

Only ``chunk_size`` ORM instances are alive at a time, so scheduling a
table with millions of rows no longer hydrates the whole queue. Instances
are detached before the session closes so callers can enqueue and mutate
them safely.

``recent_first`` orders dated job tables by date descending, with ``ID`` as
the tiebreaker. Base job tables have no date column and remain in ID order.

<a id="database.client.insert_jobs_bulk"></a>


---

#### insert_jobs_bulk

```python
def insert_jobs_bulk(jobs: List[HidroJob]) -> None
```

Insert jobs with ORM bulk mappings, bypassing the identity map.

<a id="database.client.update_job_mappings"></a>


---

#### update_job_mappings

```python
def update_job_mappings(job_name: str, mappings: List[dict]) -> None
```

Update a chunk of job mappings; every mapping needs its primary key.

