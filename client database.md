<a id="database.client"></a>

# database.client

<a id="database.client.JOB_RECORD_CHUNK"></a>


---

#### JOB\_RECORD\_CHUNK

Maximum mapping rows written by one SQLite upsert statement.

<a id="database.client.count_client"></a>


---

#### count\_client

```python
def count_client(model: ClientBase)
```

Counts a given Model in Client Database.

<a id="database.client.insert_credentials"></a>


---

#### insert\_credentials

```python
def insert_credentials(user_id, password)
```

Insert an Credentials model entrie in Client Database.

<a id="database.client.get_credentials"></a>


---

#### get\_credentials

```python
def get_credentials() -> Credentials
```

Gets the first registered Credential on Client Database and returns it.

<a id="database.client.get_token_model"></a>


---

#### get\_token\_model

```python
def get_token_model() -> Token
```

Returns the first found Token on Client Database

<a id="database.client.add_token"></a>


---

#### add\_token

```python
def add_token(client_id, token, expires)
```

Add an Token to Client Database

<a id="database.client.update_token"></a>


---

#### update\_token

```python
def update_token(RegistroID, new_token, new_expires)
```

Updates an Token on Client Database

<a id="database.client.upsert_job_records"></a>


---

#### upsert\_job\_records

```python
def upsert_job_records(records: List[dict]) -> int
```

Insert or refresh the data-row mappings produced by jobs.

The unique key is ``(DataTable, DataID)``. Re-running a job updates the
mapping to point at the latest job instead of creating a duplicate.
Records without a job identifier or data identifier are ignored.

<a id="database.client.create_job_filters"></a>


---

#### create\_job\_filters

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

<a id="database.client.count_job"></a>


---

#### count\_job

```python
def count_job(job_name: str, filters: List[elements]) -> int
```

Counts jobs registered in Client Database.

<a id="database.client.get_station_ids"></a>


---

#### get\_station\_ids

```python
def get_station_ids(job_name: str, stations=()) -> set
```

Return the station IDs that already have a job for ``job_name``.

<a id="database.client.insert_jobs"></a>


---

#### insert\_jobs

```python
def insert_jobs(jobs: List[HidroJob]) -> None
```

Insert a list of Jobs into Client Database.

<a id="database.client.update_jobs"></a>


---

#### update\_jobs

```python
def update_jobs(jobs: List[HidroJob], job_name: str) -> None
```

Updates a list of Jobs.

<a id="database.client.iter_jobs"></a>


---

#### iter\_jobs

```python
def iter_jobs(job_name: str, filters: List[elements], chunk_size: int = 1000)
```

Yield jobs in bounded keyset pages.

Only ``chunk_size`` ORM instances are alive at a time, so scheduling a
table with millions of rows no longer hydrates the whole queue. Instances
are detached before the session closes so callers can enqueue and mutate
them safely.

<a id="database.client.job_to_mapping"></a>


---

#### job\_to\_mapping

```python
def job_to_mapping(job: HidroJob) -> dict
```

Return a bulk-insert mapping for an unsaved job instance.

Bulk mappings bypass the ORM flush, so unset columns are filled from their
Python-side defaults here (for example ``Retries`` and ``LastCheck``).

<a id="database.client.insert_jobs_bulk"></a>


---

#### insert\_jobs\_bulk

```python
def insert_jobs_bulk(jobs: List[HidroJob]) -> None
```

Insert jobs with ORM bulk mappings, bypassing the identity map.

<a id="database.client.insert_job_mappings"></a>


---

#### insert\_job\_mappings

```python
def insert_job_mappings(job_name: str, mappings: List[dict]) -> None
```

Insert a chunk of job mappings without creating ORM instances.

<a id="database.client.update_job_mappings"></a>


---

#### update\_job\_mappings

```python
def update_job_mappings(job_name: str, mappings: List[dict]) -> None
```

Update a chunk of job mappings; every mapping needs its primary key.

<a id="database.client.reset_series_job_dates"></a>


---

#### reset\_series\_job\_dates

```python
def reset_series_job_dates(job_name: str,
                           station_ids,
                           to_date,
                           chunk_size: int = 1000) -> int
```

Reset stale yearly series jobs to ``to_date`` with ORM bulk updates.

Status codes are kept as integers because importing ``jobs.JobConfig``
here would create a circular import.

