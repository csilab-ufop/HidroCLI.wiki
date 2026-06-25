<a id="database"></a>

# database

Provides database connection and SQL queries throught ORM.


---

<a id="database.DatabaseType"></a>

## DatabaseType Objects

```python
class DatabaseType(StrEnum)
```

Enum to name databases


---

<a id="database.DatabaseConnection"></a>

## DatabaseConnection Objects

```python
class DatabaseConnection()
```

Class to hold database engine.

<a id="database.init_db"></a>


---

#### init\_db

```python
def init_db(db_path, db_type) -> None
```

Init an DatabaseConnection, if there is no tables, creates then

<a id="database.insert_credentials"></a>


---

#### insert\_credentials

```python
def insert_credentials(user_id, password)
```

Insert an Credentials model entrie in Client Database.

<a id="database.insert_hidro"></a>


---

#### insert\_hidro

```python
def insert_hidro(collection: List[HidroBase], has_id=False) -> None
```

Insert a list of Hidro ORM Model into Hidro Database

<a id="database.insert_jobs"></a>


---

#### insert\_jobs

```python
def insert_jobs(jobs: List[HidroJob]) -> None
```

Insert a list of Jobs into Client Database.

<a id="database.update_jobs"></a>


---

#### update\_jobs

```python
def update_jobs(jobs: List[HidroJob], job_config: JobConfig) -> None
```

Updates a list of Jobs.

<a id="database.count_client"></a>


---

#### count\_client

```python
def count_client(model: ClientBase)
```

Counts a given Model in Client Database.

<a id="database.get_credentials"></a>


---

#### get\_credentials

```python
def get_credentials() -> Credentials
```

Gets the first registered Credential on Client Database and returns it.

<a id="database.add_token"></a>


---

#### add\_token

```python
def add_token(client_id, token, expires)
```

Add an Token to Client Database

<a id="database.get_token_model"></a>


---

#### get\_token\_model

```python
def get_token_model() -> Token
```

Returns the first found Token on Client Database

<a id="database.update_token"></a>


---

#### update\_token

```python
def update_token(RegistroID, new_token, new_expires)
```

Updates an Token on Client Database

<a id="database.get_station_jobs"></a>


---

#### get\_station\_jobs

```python
def get_station_jobs(status) -> StationJobs
```

Returns all Stations Jobs on Client Database

<a id="database.get_jobs_yield"></a>


---

#### get\_jobs\_yield

```python
def get_jobs_yield(job_config, status)
```

Returns all Series Jobs on Client Database, yield then in batches

<a id="database.count_job"></a>


---

#### count\_job

```python
def count_job(job_config: JobConfig, status=None)
```

Counts jobs registered in Client Database.

<a id="database.count_hidro"></a>


---

#### count\_hidro

```python
def count_hidro(model: HidroBase)
```

Counts a given Model in Hidro Database.

<a id="database.get_states"></a>


---

#### get\_states

```python
def get_states() -> State
```

Returns registered States in Hidro Database.

<a id="database.get_rain_period"></a>


---

#### get\_rain\_period

```python
def get_rain_period()
```

Returns Stations with Rain Periods in Hidro Database.

<a id="database.get_discharge_period"></a>


---

#### get\_discharge\_period

```python
def get_discharge_period()
```

Returns Stations with Discharge Periods in Hidro Database.

<a id="database.get_sediments_period"></a>


---

#### get\_sediments\_period

```python
def get_sediments_period()
```

Returns Stations with Sediments Periods in Hidro Database.

<a id="database.get_water_period"></a>


---

#### get\_water\_period

```python
def get_water_period()
```

Returns Stations with Water Periods in Hidro Database.

<a id="database.get_stage_period"></a>


---

#### get\_stage\_period

```python
def get_stage_period()
```

Returns Stations with Stage Periods in Hidro Database.

