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
                     json_dir: str | None = None) -> (bool, dict)
```

Request data to ANA API and returns it.

When ``json_dir`` is given, the returned items are also saved there
following :func:`json_file_path`.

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

<a id="webservices.save_json"></a>


---

#### save\_json

```python
def save_json(job_name: str, params: dict, items, json_dir: str) -> str
```

Save a job payload under ``json_dir`` and return the written path.

