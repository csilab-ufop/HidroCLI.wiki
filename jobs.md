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

<a id="jobs.selectable_job_names"></a>


---

#### selectable_job_names

```python
def selectable_job_names()
```

Return every job name accepted by ``--skip`` / ``--run``.

<a id="jobs.runner"></a>

# jobs.runner

Provides routines to request and sync data on database.

<a id="jobs.runner.CONFIG"></a>


---

#### CONFIG

Frozen run configuration, set once by :func:`run` before jobs execute.

<a id="jobs.runner.BULK_SIZE"></a>


---

#### BULK_SIZE

Minimum jobs accumulated before one bulk job insert.

Independent of ``--batch-size`` (which bounds the scheduling page and queue):
a larger batch means fewer SQLite commits without hydrating more jobs.

<a id="jobs.runner.SERIES_RETRY_DEPTH"></a>


---

#### SERIES_RETRY_DEPTH

Additional same-run retry passes after the first series scheduling pass.

<a id="jobs.runner.BACKFILL_FILTER_DAYS"></a>


---

#### BACKFILL_FILTER_DAYS

Windows older than this use the read-date filter for historical backfill.

<a id="jobs.runner.PROGRESS_INTERVAL"></a>


---

#### PROGRESS_INTERVAL

Seconds between progress lines emitted by the writer thread.

<a id="jobs.runner.WRITER_IDLE_TIMEOUT"></a>


---

#### WRITER_IDLE_TIMEOUT

Seconds to wait for a result before flushing a partial writer batch.

<a id="jobs.runner.ADAPTIVE_INITIAL"></a>


---

#### ADAPTIVE_INITIAL

Initial in-flight request limit for adaptive concurrency.

<a id="jobs.runner.ADAPTIVE_INCREASE_AFTER"></a>


---

#### ADAPTIVE_INCREASE_AFTER

Successful requests before the additive limit grows by one, after a throttle.

<a id="jobs.runner.ADAPTIVE_PAUSE"></a>


---

#### ADAPTIVE_PAUSE

Base pause (seconds) after the API asks us to slow down.

<a id="jobs.runner.SHUTDOWN_GRACE_SECONDS"></a>


---

#### SHUTDOWN_GRACE_SECONDS

Maximum time a first signal may spend draining and flushing.

<a id="jobs.runner.SHUTDOWN_HARD_MARGIN"></a>


---

#### SHUTDOWN_HARD_MARGIN

Extra seconds before the watchdog force-exits a blocked shutdown.

<a id="jobs.runner.install_signal_handlers"></a>


---

#### install_signal_handlers

```python
def install_signal_handlers() -> None
```

Install termination handlers for the main thread.

The handler sets the stop event, starts the watchdog, and leaves the
bounded drain and writer flush to the request loop.

<a id="jobs.runner.restore_signal_handlers"></a>


---

#### restore_signal_handlers

```python
def restore_signal_handlers() -> None
```

Restore handlers saved by :func:`install_signal_handlers`.

<a id="jobs.runner.shutdown_requested"></a>


---

#### shutdown_requested

```python
def shutdown_requested() -> bool
```

Return True when a handled termination signal was received.

<a id="jobs.runner.shutdown_exit_code"></a>


---

#### shutdown_exit_code

```python
def shutdown_exit_code() -> int
```

Return a nonzero code only when the shutdown was incomplete.


---

<a id="jobs.runner._AdaptiveLimiter"></a>

## _AdaptiveLimiter Objects

```python
class _AdaptiveLimiter()
```

Limit in-flight requests and adapt to server back-pressure.

The limit doubles each full window of successes during the initial ramp
(TCP-style slow start), then grows additively after a throttle. A throttle
response (429/5xx) halves the limit and applies a short jittered pause so
retries do not synchronise. This avoids bursting the API without a fixed
cap while still reaching the server's capacity quickly.

<a id="jobs.runner._AdaptiveLimiter.acquire"></a>


---

#### acquire

```python
def acquire() -> None
```

Block until an in-flight slot is available.

<a id="jobs.runner._AdaptiveLimiter.release"></a>


---

#### release

```python
def release() -> None
```

Return an in-flight slot.

<a id="jobs.runner._AdaptiveLimiter.success"></a>


---

#### success

```python
def success() -> None
```

Record a successful request and grow the limit.

<a id="jobs.runner._AdaptiveLimiter.throttled"></a>


---

#### throttled

```python
def throttled() -> None
```

Halve the limit and pause briefly after a throttle response.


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

<a id="jobs.runner.WRITE_SIZES"></a>


---

#### WRITE_SIZES

Rows buffered per dataset before one writer commit.

Base jobs use 1, so every response is written immediately. Series values keep
each write near the SQLite throughput knee while bounding the buffer.

<a id="jobs.runner.telemetry_range"></a>


---

#### telemetry_range

```python
def telemetry_range(remaining: timedelta) -> str
```

Return the smallest range token that covers ``remaining``.

<a id="jobs.runner.telemetry_windows"></a>


---

#### telemetry_windows

```python
def telemetry_windows(start, end, active=False)
```

Return ``(Date, Range)`` windows for a station telemetry period.

A midnight Fim is treated as inclusive dates. A Fim with a time uses the
exact datetime difference, allowing HORA/MINUTO tails. An active station
(null Fim) always uses DIAS_30. A sub-day range is only used for the final
tail, because Data de Busca is date-only.

<a id="jobs.runner.create_telemetry_jobs"></a>


---

#### create_telemetry_jobs

```python
def create_telemetry_jobs(stations, job_config, today=None) -> None
```

Create or update the telemetry jobs for the given station rows.

Stations are processed in bounded batches. A station is never split across
batches, so the same ``(StationID, Date)`` window cannot be inserted twice.

<a id="jobs.runner.check_telemetry_job"></a>


---

#### check_telemetry_job

```python
def check_telemetry_job(job_config: JobConfig) -> None
```

Create/update telemetry jobs, then request the pending or failed ones.

Stations without any job get a full plan. Existing stations are only
reconciled when a date window was requested, otherwise only active
stations receive new tail windows once the latest one is exhausted.
Invalid inventory periods are skipped while windows are planned.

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

<a id="jobs.runner.trigger_jobs"></a>


---

#### trigger_jobs

```python
def trigger_jobs(job_config: JobConfig, retry_depth: int = 0) -> None
```

Trigger pending and failed jobs, optionally retrying within the run.

In ``--read-json`` mode this splits into a cache-only pass followed by a
limiter-controlled API pass for the remaining misses.

<a id="jobs.runner.create_series_jobs"></a>


---

#### create_series_jobs

```python
def create_series_jobs(stations_data: List,
                       job_config: JobConfig,
                       bar=None,
                       stats=None) -> int
```

Creates Series Jobs for each station received for a given JobConfig.
Preprocess all years from "Start Date" to "End Date" that will become a job request.
Jobs are written in bounded chunks to keep memory flat.

``bar`` and ``stats`` may be shared with the date-window reconciliation step
so one Check bar reports both created and updated jobs.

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
def update_series_job_windows(job_config: JobConfig,
                              stations_data,
                              bar=None,
                              stats=None)
```

Reconcile existing series jobs with the requested station windows.

Jobs whose dates already match a desired yearly window are kept
untouched. When a window changed, an overlapping job is reused and its
dates are updated; if no overlap exists, a new job is inserted. Jobs
outside the requested interval are kept but are not queued for this run
(see :func:`create_job_filters`).

``bar`` and ``stats`` may be shared with missing-job creation so one Check
bar reports both created and updated jobs.

<a id="jobs.runner.update_series_job"></a>


---

#### update_series_job

```python
def update_series_job(job_config: JobConfig, station_ids=None) -> None
```

Reconcile open stations so their windows reach yesterday.

Reconciliation goes through :func:`update_series_job_windows`, which
splits the remaining time into yearly windows instead of extending one
window past the API limit. Stations whose periods are all closed are left
untouched. When ``station_ids`` is given, only those stations are
reconciled; the caller uses this to skip stations it just created.

<a id="jobs.runner.trigger_job"></a>


---

#### trigger_job

```python
def trigger_job(job_config: JobConfig,
                filters,
                total: int,
                read_json: Optional[bool] = None,
                allow_api_fallback: bool = True,
                label: str = "Request") -> None
```

Request every job matching ``filters`` for one JobConfig.

Jobs are streamed in pages and only a bounded number of futures is kept in
flight. The queue is bounded so slow writes apply backpressure to workers.
A tqdm bar reports jobs completed against ``total`` on a terminal; when
output is redirected the writer's throttled heartbeat lines report progress
instead.

``read_json`` overrides :attr:`CONFIG.READ_JSON` for this phase. Network
runs use an adaptive in-flight limiter so the API is not bursted; cache-only
phases keep their fixed thread count and skip the limiter.

<a id="jobs.runner.HTTP_ERROR_BODY_LIMIT"></a>


---

#### HTTP_ERROR_BODY_LIMIT

Maximum response-body characters printed for an unhandled HTTP error.

<a id="jobs.runner.handle_job_request"></a>


---

#### handle_job_request

```python
def handle_job_request(job: HidroJob,
                       job_config: JobConfig,
                       read_json: Optional[bool] = None,
                       allow_api_fallback: bool = True) -> None
```

Request one job, validate it and enqueue the result.

Skips the write for unauthorized or transient request errors, leaving the
job PENDING so a later run retries it.

A cache-only phase passes ``allow_api_fallback=False``: a cache miss raises
:class:`CacheMiss`, which leaves the job PENDING without counting an API
error so a later limiter-controlled pass can request it.

<a id="jobs.runner.db_writer"></a>


---

#### db_writer

```python
def db_writer(interactive=False) -> None
```

Single Writer Thread running during an Job.
Consumes an Queue writen by each worker and write data in batches.

A partial batch is written after ``WRITER_IDLE_TIMEOUT`` seconds without a
new result, so a throttle pause does not hold data in memory.

When ``interactive`` is true (a live tqdm bar is active), the writer skips
the throttled heartbeat and final summary, since the bar reports progress.
Otherwise (output is redirected) it emits those lines.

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

<a id="jobs.runner.run"></a>


---

#### run

```python
def run(config: Config)
```

Run every base and series job using ``config``.

