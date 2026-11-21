<a id="webservices"></a>

# webservices

Provides request functionalities to ANA HidroWebservices API

<a id="webservices.request_hidro_ws"></a>


---

#### request\_hidro\_ws

```python
def request_hidro_ws(endpoint, headers, params={})
```

Make a request to ANA API and returns the json.

**Raises**:

- `PermissionError`: when the API rejects the access token (HTTP 401).

<a id="webservices.request_token"></a>


---

#### request\_token

```python
def request_token(client_id: str,
                  client_password: str,
                  max_retries=3,
                  retry_delay=2)
```

Request an token to ANA API and returns it.

<a id="webservices.request_job_data"></a>


---

#### request\_job\_data

```python
def request_job_data(job_name: str,
                     token: str,
                     params: dict,
                     save_json: bool = False,
                     json_dir: str = "json",
                     read_json: bool = False) -> (bool, dict)
```

Request data to ANA API and returns it.

When ``read_json`` is true, a payload previously saved under ``json_dir``
is returned without contacting the API. Missing or unreadable payloads
fall back to the API.

When ``save_json`` is true, payloads fetched from the API are also written
under ``json_dir`` following :func:`json_file_path`.

**Raises**:

- `PermissionError`: when the API rejects the access token (HTTP
401), so the caller can skip the job without retrying it.

**Returns**:

``(True, items)`` on success, ``(False, [])`` on a request
failure.

<a id="webservices.json_file_path"></a>


---

#### json\_file\_path

```python
def json_file_path(job_name: str, params: dict, json_dir: str) -> str
```

Return the file path where a job payload is saved under ``json_dir``.

The layout mirrors the repository's ``json/`` directory:

- base jobs: ``<dir>/<Job>.json``
- ``Estacao``: ``<dir>/Estacao/Estacao_<UF>.json``
- series jobs: ``<dir>/<Job>/station_<code>_<start>_<end>.json``

<a id="webservices.load_response"></a>


---

#### load\_response

```python
def load_response(job_name: str, params: dict, json_dir: str)
```

Load a job payload saved under ``json_dir`` and return it.

<a id="webservices.save_response"></a>


---

#### save\_response

```python
def save_response(job_name: str, params: dict, items, json_dir: str) -> str
```

Save a job payload under ``json_dir`` and return the written path.

