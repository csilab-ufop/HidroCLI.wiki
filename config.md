<a id="config"></a>

# Config

Provides general config to HidroCLI application.


---

<a id="config.Config"></a>

## Config Objects

```python
class Config(NamedTuple)
```

Frozen run configuration built once from command-line arguments.

Holds the user-facing settings that would otherwise live as mutable module
globals. ``BULK_SIZE`` stays a plain module constant in
``hidrocli.jobs.runner``: it is a tuning knob, not a CLI flag.

<a id="config.parse_config"></a>


---

#### parse_config

```python
def parse_config(argv=None)
```

Parse command-line arguments into a frozen :class:`Config`.

<a id="config.setup_logger"></a>


---

#### setup_logger

```python
def setup_logger(config: Config = Config())
```

Setup logger object accross application.

<a id="config.setup_database"></a>


---

#### setup_database

```python
def setup_database(config: Config)
```

Setup Hidro and Client Database.

