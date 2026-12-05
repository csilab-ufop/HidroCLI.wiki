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

<a id="database.hidro.get_states"></a>


---

#### get_states

```python
@retry_on_lock
def get_states() -> State
```

Returns registered States in Hidro Database.

<a id="database.hidro.get_period"></a>


---

#### get_period

```python
@retry_on_lock
def get_period(model_name: str,
               only_code=False,
               with_null_end_date=False,
               cutoff=None)
```

Return stations with initial and final periods for a given table.

``with_null_end_date`` includes periods that are open or whose end is after
``cutoff`` (default: now), so future inventory ends are treated as active.

<a id="database.hidro.get_telemetry_stations"></a>


---

#### get_telemetry_stations

```python
@retry_on_lock
def get_telemetry_stations(station_codes=None)
```

Return stations that have an inventory telemetry period.

Yields ``(Codigo, PeriodoTelemetricaInicio, PeriodoTelemetricaFim)`` rows
for stations whose start date is known. When ``station_codes`` is given,
only those codes are returned.

<a id="database.hidro.normalize_periods"></a>


---

#### normalize_periods

```python
def normalize_periods(period_pairs, today=None)
```

Return valid, merged intervals and the invalid source pairs.

A pair with no start is ignored. Reversed pairs and starts after ``today``
are returned as invalid. Overlapping or adjacent finite intervals merge;
finite disjoint intervals stay separate. If any valid pair has no end, all
valid pairs merge into one open-ended interval starting at the earliest
start.

Returns ``(intervals, invalid)`` where each interval is ``(start, end)``
and ``end`` may be ``None``.

<a id="database.hidro.upsert_items"></a>


---

#### upsert_items

```python
@retry_on_lock
def upsert_items(job_name: str, items) -> int
```

Insert or update ``items`` for the job's Hidro model.

Existing rows are updated with ORM bulk mappings; new rows are inserted
with a Core executemany. Returns the number of new rows inserted.

<a id="database.hidro.get_registro_ids"></a>


---

#### get_registro_ids

```python
@retry_on_lock
def get_registro_ids(job_name: str, items)
```

Return the local ``RegistroID`` for items already written to Hidro DB.

The result follows the order of ``items`` and contains ``None`` for rows
that could not be matched.

<a id="database.hidro.get_qual_agua_ids"></a>


---

#### get_qual_agua_ids

```python
@retry_on_lock
def get_qual_agua_ids(items)
```

Return existing QualAgua ``(station, date) -> RegistroID`` mappings.

