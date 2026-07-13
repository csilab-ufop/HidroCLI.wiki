<a id="database.client"></a>

# database.client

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

<a id="database.client.count_job"></a>


---

#### count\_job

```python
def count_job(job_name: str, filters: List[elements]) -> int
```

Counts jobs registered in Client Database.

<a id="database.client.get_jobs"></a>


---

#### get\_jobs

```python
def get_jobs(job_name: str, filters: List[elements])
```

Returns all Series Jobs on Client Database, yield then in batches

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

