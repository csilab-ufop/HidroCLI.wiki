<a id="database.hidro"></a>

# database.hidro

<a id="database.hidro.insert_hidro"></a>


---

#### insert\_hidro

```python
def insert_hidro(collection: List[HidroBase], expire=True) -> List[HidroBase]
```

Insert a list of Hidro ORM Model into Hidro Database

<a id="database.hidro.count_hidro"></a>


---

#### count\_hidro

```python
def count_hidro(model: HidroBase)
```

Counts a given Model in Hidro Database.

<a id="database.hidro.get_states"></a>


---

#### get\_states

```python
def get_states() -> State
```

Returns registered States in Hidro Database.

<a id="database.hidro.get_period"></a>


---

#### get\_period

```python
def get_period(model_name: str, only_code=False, with_null_end_date=False)
```

Returns stations with initial and final periods for an given table in Hidro Database.

