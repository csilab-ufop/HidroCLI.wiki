<a id="database.hidro"></a>

# Hidro Database

<a id="database.hidro.coerce_value"></a>


---

#### coerce_value

```python
def coerce_value(value)
```

Best-effort JSON/date coercion for a raw ANA value.

<a id="database.hidro.normalize_items"></a>


---

#### normalize_items

```python
def normalize_items(job_name, items)
```

Rename ANA keys to model attributes and coerce types in one pass.

<a id="database.hidro.insert_hidro"></a>


---

#### insert_hidro

```python
def insert_hidro(collection: List[HidroBase], expire=True) -> List[HidroBase]
```

Insert a list of Hidro ORM Model into Hidro Database

<a id="database.hidro.make_vertical_cross_section"></a>


---

#### make_vertical_cross_section

```python
def make_vertical_cross_section(item: dict, parent_id: int)
```

Build a vertical cross-section row linked to its parent section.

<a id="database.hidro.count_hidro"></a>


---

#### count_hidro

```python
def count_hidro(model: HidroBase)
```

Counts a given Model in Hidro Database.

<a id="database.hidro.get_states"></a>


---

#### get_states

```python
def get_states() -> State
```

Returns registered States in Hidro Database.

<a id="database.hidro.get_period"></a>


---

#### get_period

```python
def get_period(model_name: str, only_code=False, with_null_end_date=False)
```

Returns stations with initial and final periods for an given table in Hidro Database.

<a id="database.hidro.handle_batch_update"></a>


---

#### handle_batch_update

```python
def handle_batch_update(job_name: str, items)
```

Upsert ``items`` into the job's Hidro model.

Only the key columns are read for existing rows; updates are sent through
ORM bulk mappings and committed once per chunk. This keeps memory flat and
makes repeated loads actually update existing rows.

Returns the list of newly created rows (not yet inserted).

<a id="database.hidro.get_registro_ids"></a>


---

#### get_registro_ids

```python
def get_registro_ids(job_name: str, items)
```

Return the local ``RegistroID`` for items already written to Hidro DB.

The result follows the order of ``items`` and contains ``None`` for rows
that could not be matched.

<a id="database.hidro.get_qual_agua_ids"></a>


---

#### get_qual_agua_ids

```python
def get_qual_agua_ids(items)
```

Return existing QualAgua ``(station, date) -> RegistroID`` mappings.

