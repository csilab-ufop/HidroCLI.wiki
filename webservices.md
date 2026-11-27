<a id="webservices"></a>

# WebServices

Provides request functionalities to ANA HidroWebservices API

<a id="webservices.request_token"></a>


---

#### request_token

```python
def request_token(client_id: str,
                  client_password: str,
                  max_retries=3,
                  retry_delay=2)
```

Request an token to ANA API and returns it.

A 429 or 5xx response is re-raised immediately so the caller can throttle
the request pool without retrying the token endpoint.

<a id="webservices.request_job_data"></a>


---

#### request_job_data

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
under ``json_dir`` following :func:`_json_file_path`.

**Raises**:

- `requests.exceptions.HTTPError`: when the API returns a non-2xx
status, propagated from :func:`_request_hidro_ws`.

**Returns**:

``(True, items)`` on success, ``(False, [])`` on a request
failure.

