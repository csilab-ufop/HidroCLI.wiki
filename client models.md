<a id="models.client"></a>

# models.client

Provides models for Client Database.


---

<a id="models.client.Credentials"></a>

## Credentials Objects

```python
class Credentials(ClientBase)
```

Database model for storing client authentication credentials.


---

<a id="models.client.Token"></a>

## Token Objects

```python
class Token(ClientBase)
```

Database model for storing client token.


---

<a id="models.client.HidroJob"></a>

## HidroJob Objects

```python
class HidroJob(ClientBase)
```

Abstract Database model with basic attributes for a concrete Job Model.


---

<a id="models.client.BaseJobs"></a>

## BaseJobs Objects

```python
class BaseJobs(HidroJob)
```

Database model for storing Base Jobs.


---

<a id="models.client.StationJobs"></a>

## StationJobs Objects

```python
class StationJobs(HidroJob)
```

Database model for storing Station Jobs.


---

<a id="models.client.SeriesJobs"></a>

## SeriesJobs Objects

```python
class SeriesJobs(HidroJob)
```

Database model for storing Series Jobs.

