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
def request_job_data(job_name: str, token: str, params: dict) -> (bool, dict)
```

Request data to ANA API and returns it.

