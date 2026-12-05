<a id="webservices"></a>

# WebServices

Provides request functionalities to ANA HidroWebservices API


---

<a id="webservices.CacheMiss"></a>

## CacheMiss Objects

```python
class CacheMiss(Exception)
```

Raised when a cached payload is missing and API fallback is disabled.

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
                     read_json: bool = False,
                     on_cache_hit=None,
                     on_cache_miss=None,
                     allow_api_fallback: bool = True) -> (bool, dict)
```

Request data to ANA API and returns it.

When ``read_json`` is true, a payload previously saved under ``json_dir``
is returned without contacting the API. Successful cache loads call
``on_cache_hit``; missing or unreadable payloads call ``on_cache_miss`` and
fall back to the API, unless ``allow_api_fallback`` is false. In that case
the miss is raised as :class:`CacheMiss` so a later API pass can handle it.

When ``save_json`` is true, payloads fetched from the API are also written
under ``json_dir`` following :func:`_json_file_path`.

**Raises**:

- `CacheMiss`: when ``read_json`` is true, ``allow_api_fallback`` is
false, and the cached payload is missing or unreadable.
- `requests.exceptions.HTTPError`: when the API returns a non-2xx
status, propagated from :func:`_request_hidro_ws`.

**Returns**:

``(True, items)`` on success, ``(False, [])`` on a request
failure.

