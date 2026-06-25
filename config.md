<a id="config"></a>

# config

Provides general config to HidroDB application.

<a id="config.setup_logger"></a>


---

#### setup\_logger

```python
def setup_logger(log_level)
```

Setup logger object accross application.

<a id="config.setup_database"></a>


---

#### setup\_database

```python
def setup_database(user_id, password)
```

Setup Hidro and Client Database.


---

<a id="config.HidroResource"></a>

## HidroResource Objects

```python
class HidroResource(StrEnum)
```

Enum to hold basic resources data that does not require Threads.


---

<a id="config.JobConfig"></a>

## JobConfig Objects

```python
class JobConfig(StrEnum)
```

Enum to hold Hidro Jobs that will run with threads.

