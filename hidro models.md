<a id="models.hidro"></a>

# models.hidro

Provides models for Hidro Database.


---

<a id="models.hidro.HidroBaseModel"></a>

## HidroBaseModel Objects

```python
class HidroBaseModel(HidroBase)
```

Abstract model to hold commom attributes to Hidro Models.

<a id="models.hidro.HidroBaseModel.RegistroID"></a>


---

#### RegistroID

int: unique record identifier.

<a id="models.hidro.HidroBaseModel.DataIns"></a>


---

#### DataIns

datetime: date of insertion of the record.

<a id="models.hidro.HidroBaseModel.DataAlt"></a>


---

#### DataAlt

datetime: date of last modification of the record.


---

<a id="models.hidro.Basin"></a>

## Basin Objects

```python
class Basin(HidroBaseModel)
```

Database model for storing Basins data.


---

<a id="models.hidro.SubBasin"></a>

## SubBasin Objects

```python
class SubBasin(HidroBaseModel)
```

Database model for storing Sub Basins data.


---

<a id="models.hidro.Entity"></a>

## Entity Objects

```python
class Entity(HidroBaseModel)
```

Database model for storing Entity data.


---

<a id="models.hidro.Township"></a>

## Township Objects

```python
class Township(HidroBaseModel)
```

Database model for storing Township data.


---

<a id="models.hidro.River"></a>

## River Objects

```python
class River(HidroBaseModel)
```

Database model for storing Rivers data.


---

<a id="models.hidro.State"></a>

## State Objects

```python
class State(HidroBaseModel)
```

Database model for storing States data.


---

<a id="models.hidro.Station"></a>

## Station Objects

```python
class Station(HidroBaseModel)
```

Database model for storing Stations data.


---

<a id="models.hidro.Rain"></a>

## Rain Objects

```python
class Rain(HidroBaseModel)
```

Database model for storing Rain data.


---

<a id="models.hidro.DischargeSummary"></a>

## DischargeSummary Objects

```python
class DischargeSummary(HidroBaseModel)
```

Database model for storing Discharge Summary  data.


---

<a id="models.hidro.Sediments"></a>

## Sediments Objects

```python
class Sediments(HidroBaseModel)
```

Database model for storing Sediments data.


---

<a id="models.hidro.Stage"></a>

## Stage Objects

```python
class Stage(HidroBaseModel)
```

Database model for storing Stage data.


---

<a id="models.hidro.DischargeFlow"></a>

## DischargeFlow Objects

```python
class DischargeFlow(HidroBaseModel)
```

Database model for storing Discharge Flow data.


---

<a id="models.hidro.WaterQuality"></a>

## WaterQuality Objects

```python
class WaterQuality(HidroBaseModel)
```

Database model for storing Water Quality data.


---

<a id="models.hidro.WaterQualityStatus"></a>

## WaterQualityStatus Objects

```python
class WaterQualityStatus(HidroBaseModel)
```

Database model for storing Water Quality Status data.


---

<a id="models.hidro.Granulometry"></a>

## Granulometry Objects

```python
class Granulometry(HidroBaseModel)
```

Database model for storing Granulometry data.


---

<a id="models.hidro.CrossSection"></a>

## CrossSection Objects

```python
class CrossSection(HidroBase)
```

Database model for storing Cross Section data.


---

<a id="models.hidro.VerticalCrossSection"></a>

## VerticalCrossSection Objects

```python
class VerticalCrossSection(HidroBaseModel)
```

Database model for storing Vertical Cross Section data.


---

<a id="models.hidro.FlowRate"></a>

## FlowRate Objects

```python
class FlowRate(HidroBaseModel)
```

Database model for storing Flow Rate data.

