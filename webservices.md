<a id="webservices"></a>

# webservices

Provides request functionalities to ANA HidroWebservices API


---

<a id="webservices.HidroEndpoint"></a>

## HidroEndpoint Objects

```python
class HidroEndpoint(StrEnum)
```

Enum to hold endpoins.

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

<a id="webservices.request_data"></a>


---

#### request\_data

```python
def request_data(token: str, endpoint: HidroEndpoint,
                 params: dict) -> (bool, dict)
```

Request data to ANA API and returns it.

<a id="webservices.get_file_path"></a>


---

#### get\_file\_path

```python
def get_file_path(endpoint: HidroEndpoint, params: dict) -> str
```

Returns file path to save returned json.

