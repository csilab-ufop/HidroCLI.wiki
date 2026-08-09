<a id="models.hidro"></a>

# models.hidro

Provides ORM models for Hidro Database.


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

<a id="models.hidro.Basin.Nome"></a>


---

#### Nome

string: name of the hydrographic basin.

<a id="models.hidro.Basin.Codigo"></a>


---

#### Codigo

int: unique identifier of hydrographic basin.


---

<a id="models.hidro.SubBasin"></a>

## SubBasin Objects

```python
class SubBasin(HidroBaseModel)
```

Database model for storing Sub Basins data.

<a id="models.hidro.SubBasin.Nome"></a>


---

#### Nome

string: name of the hydrographic sub-basin.

<a id="models.hidro.SubBasin.Codigo"></a>


---

#### Codigo

int: unique identifier of hydrographic sub-basin.

<a id="models.hidro.SubBasin.BaciaCodigo"></a>


---

#### BaciaCodigo

int: identifier of which basin the given sub-basin belongs.


---

<a id="models.hidro.Entity"></a>

## Entity Objects

```python
class Entity(HidroBaseModel)
```

Database model for storing Entity data.

<a id="models.hidro.Entity.Nome"></a>


---

#### Nome

string: name of the entity.

<a id="models.hidro.Entity.Sigla"></a>


---

#### Sigla

string: acronym of the entity.

<a id="models.hidro.Entity.Codigo"></a>


---

#### Codigo

int: unique identifier of the entity.


---

<a id="models.hidro.Township"></a>

## Township Objects

```python
class Township(HidroBaseModel)
```

Database model for storing Township data.

<a id="models.hidro.Township.Nome"></a>


---

#### Nome

string: name of the town.

<a id="models.hidro.Township.Codigo"></a>


---

#### Codigo

int: unique identifier of the town on Hidro.

<a id="models.hidro.Township.CodigoIBGE"></a>


---

#### CodigoIBGE

int: identifier of the town based on IBGE.


---

<a id="models.hidro.River"></a>

## River Objects

```python
class River(HidroBaseModel)
```

Database model for storing Rivers data.

<a id="models.hidro.River.Nome"></a>


---

#### Nome

string: the name of the river.

<a id="models.hidro.River.Codigo"></a>


---

#### Codigo

int: unique identifier of the river.

<a id="models.hidro.River.Jurisdicao"></a>


---

#### Jurisdicao

int: river jurisdiction.
1 - Federal
2 - State
3 - Undefined

<a id="models.hidro.River.BaciaCodigo"></a>


---

#### BaciaCodigo

int: identifier of which basin the given river belongs.

<a id="models.hidro.River.SubBaciaCodigo"></a>


---

#### SubBaciaCodigo

int: identifier of which sub-basin the given river belongs.


---

<a id="models.hidro.State"></a>

## State Objects

```python
class State(HidroBaseModel)
```

Database model for storing States data.

<a id="models.hidro.State.Nome"></a>


---

#### Nome

string: name of the state.

<a id="models.hidro.State.Sigla"></a>


---

#### Sigla

int: acronym of the state.

<a id="models.hidro.State.Codigo"></a>


---

#### Codigo

int: unique identifier of the state on Hidro.

<a id="models.hidro.State.CodigoIBGE"></a>


---

#### CodigoIBGE

int: identifier of the state on IBGE.


---

<a id="models.hidro.Station"></a>

## Station Objects

```python
class Station(HidroBaseModel)
```

Database model for storing Stations data.

<a id="models.hidro.Station.Altitude"></a>


---

#### Altitude

float: altitude of the station.

<a id="models.hidro.Station.AreaDrenagem"></a>


---

#### AreaDrenagem

float: drainage area of the station in km2.

<a id="models.hidro.Station.CodigoAdicional"></a>


---

#### CodigoAdicional

string: original or additional identifier of the station.

<a id="models.hidro.Station.OperadoraUnidade"></a>


---

#### OperadoraUnidade

int: code of the operator unity of the station.

<a id="models.hidro.Station.PeriodoClimatologicaFim"></a>


---

#### PeriodoClimatologicaFim

datetime: final date of observation of climatology on the station.

<a id="models.hidro.Station.PeriodoClimatologicaInicio"></a>


---

#### PeriodoClimatologicaInicio

datetime: start date of observation of climatology on the station.

<a id="models.hidro.Station.PeriodoEscalaFim"></a>


---

#### PeriodoEscalaFim

datetime: final date of observation of scale on the station.

<a id="models.hidro.Station.PeriodoEscalaInicio"></a>


---

#### PeriodoEscalaInicio

datetime: start date of observation of scale the station.

<a id="models.hidro.Station.PeriodoPiezometriaFim"></a>


---

#### PeriodoPiezometriaFim

datetime: final date of observation of piezometry on the station.

<a id="models.hidro.Station.PeriodoPiezometriaInicio"></a>


---

#### PeriodoPiezometriaInicio

datetime: start date of observation of piezometry on the station.

<a id="models.hidro.Station.PeriodoPluviometroFim"></a>


---

#### PeriodoPluviometroFim

datetime: final date of observation of pluviometry on the station.

<a id="models.hidro.Station.PeriodoPluviometroInicio"></a>


---

#### PeriodoPluviometroInicio

datetime: start date of observation of pluviometry on the station.

<a id="models.hidro.Station.PeriodoQualAguaFim"></a>


---

#### PeriodoQualAguaFim

datetime: final date of observation of water quality on the station.

<a id="models.hidro.Station.PeriodoQualAguaInicio"></a>


---

#### PeriodoQualAguaInicio

datetime: start date of observation of water quality on the station.

<a id="models.hidro.Station.PeriodoRegistradorChuvaFim"></a>


---

#### PeriodoRegistradorChuvaFim

datetime: final date of observation of rain on the station.

<a id="models.hidro.Station.PeriodoRegistradorChuvaInicio"></a>


---

#### PeriodoRegistradorChuvaInicio

datetime: start date of observation of rain on the station.

<a id="models.hidro.Station.PeriodoRegistradorNivelFim"></a>


---

#### PeriodoRegistradorNivelFim

datetime: final date of observation of level registry on the station.

<a id="models.hidro.Station.PeriodoRegistradorNivelInicio"></a>


---

#### PeriodoRegistradorNivelInicio

datetime: start date of observation of level registry on the station.

<a id="models.hidro.Station.PeriodoSedimentosFim"></a>


---

#### PeriodoSedimentosFim

datetime: final date of observation of sediments on the station.

<a id="models.hidro.Station.PeriodoSedimentosInicio"></a>


---

#### PeriodoSedimentosInicio

datetime: start date of observation of sediments on the station.

<a id="models.hidro.Station.PeriodoTanqueEvapoFim"></a>


---

#### PeriodoTanqueEvapoFim

datetime: final date of observation of tank evaporation on the station.

<a id="models.hidro.Station.PeriodoTanqueEvapoInicio"></a>


---

#### PeriodoTanqueEvapoInicio

datetime: start date of observation of tank evaporation on the station.

<a id="models.hidro.Station.PeriodoTelemetricaFim"></a>


---

#### PeriodoTelemetricaFim

datetime: final date of observation of telemetry on the station.

<a id="models.hidro.Station.PeriodoTelemetricaInicio"></a>


---

#### PeriodoTelemetricaInicio

datetime: start date of observation of telemetry on the station.

<a id="models.hidro.Station.UltimaAtualizacao"></a>


---

#### UltimaAtualizacao

datetime: date of last alteration of station data.

<a id="models.hidro.Station.Nome"></a>


---

#### Nome

string: name of the station.

<a id="models.hidro.Station.Latitude"></a>


---

#### Latitude

float: latitude of the station.

<a id="models.hidro.Station.Longitude"></a>


---

#### Longitude

float: longitude of the station.

<a id="models.hidro.Station.MunicipioCodigo"></a>


---

#### MunicipioCodigo

int: identifier of the town which the station is located.

<a id="models.hidro.Station.EstadoCodigo"></a>


---

#### EstadoCodigo

int: identifier of the state which the station is located.

<a id="models.hidro.Station.OperadoraCodigo"></a>


---

#### OperadoraCodigo

int: identifier of the operator of the station.

<a id="models.hidro.Station.OperadoraSubUnidade"></a>


---

#### OperadoraSubUnidade

int: identifier of the operator sub-unity of the station.

<a id="models.hidro.Station.Operando"></a>


---

#### Operando

int: identifies if the station still operating. 0 - No. 1 - Yes.

<a id="models.hidro.Station.ResponsavelCodigo"></a>


---

#### ResponsavelCodigo

int: identifier of who owns jurisdiction over the station.

<a id="models.hidro.Station.ResponsavelUnidade"></a>


---

#### ResponsavelUnidade

int: identifier of the unity which belongs the station.

<a id="models.hidro.Station.RioCodigo"></a>


---

#### RioCodigo

int: identifier of the river where is the station.

<a id="models.hidro.Station.SubBaciaCodigo"></a>


---

#### SubBaciaCodigo

int: identifier of the sub-basin where is the station.

<a id="models.hidro.Station.TipoEstacaoClimatologica"></a>


---

#### TipoEstacaoClimatologica

int: identifies if the station makes climatological measurements. 0 - No. 1 - Yes.

<a id="models.hidro.Station.TipoEstacaoDescLiquida"></a>


---

#### TipoEstacaoDescLiquida

int: identifies if the station makes discharge flow measurements. 0 - No. 1 - Yes.

<a id="models.hidro.Station.TipoEstacao"></a>


---

#### TipoEstacao

int: type of the station. 1 - Pluviometry. 2 - Fluviometry.

<a id="models.hidro.Station.TipoEstacaoEscala"></a>


---

#### TipoEstacaoEscala

int: identifies if the station measures stage with scale. 0 - No. 1 - Yes.

<a id="models.hidro.Station.TipoEstacaoPiezometria"></a>


---

#### TipoEstacaoPiezometria

int: identifies if the station makes piezometric measurements. 0 - No. 1 - Yes.

<a id="models.hidro.Station.TipoEstacaoPluviometro"></a>


---

#### TipoEstacaoPluviometro

int: identifies if the station makes pluviometric measurements. 0 - No. 1 - Yes.

<a id="models.hidro.Station.TipoEstacaoQualAgua"></a>


---

#### TipoEstacaoQualAgua

int: identifies if the station makes water quality measurements. 0 - No. 1 - Yes.

<a id="models.hidro.Station.TipoEstacaoRegistradorChuva"></a>


---

#### TipoEstacaoRegistradorChuva

int: identifies if the station makes rain registries measurements. 0 - No. 1 - Yes.

<a id="models.hidro.Station.TipoEstacaoRegistradorNivel"></a>


---

#### TipoEstacaoRegistradorNivel

int: identifies if the station measures stage with level registries. 0 - No. 1 - Yes.

<a id="models.hidro.Station.TipoEstacaoSedimentos"></a>


---

#### TipoEstacaoSedimentos

int: identifies if the station makes sediments measurements. 0 - No. 1 - Yes.

<a id="models.hidro.Station.TipoEstacaoTanqueEvapo"></a>


---

#### TipoEstacaoTanqueEvapo

int: identifies if the station makes tank evaporation measurements. 0 - No. 1 - Yes.

<a id="models.hidro.Station.TipoEstacaoTelemetrica"></a>


---

#### TipoEstacaoTelemetrica

int: identifies if the station makes telemetric measurements. 0 - No. 1 - Yes.

<a id="models.hidro.Station.TipoRedeBasica"></a>


---

#### TipoRedeBasica

int: identifies if the station is basic type. 0 - No. 1 - Yes.

<a id="models.hidro.Station.TipoRedeCaptacao"></a>


---

#### TipoRedeCaptacao

int: identifies if the station has captation.
0 - No.
1 - Domestic use.
2 - Industrial use.
3 - Irrigation use.
4 - Recreational use.
5 - Fish farming.
6 - Generation.
7 - General.

<a id="models.hidro.Station.TipoRedeClasseVazao"></a>


---

#### TipoRedeClasseVazao

int:
0 - No.
1 - Observated flow rate.
2 - Natural flow rate.
3 - Equivalent flow rate.
4 - Turbinated flow rate.
5 - Poured flow rate.
6 - Afluent flow rate.
7 - Bottom flow rate.

<a id="models.hidro.Station.TipoRedeCursoDagua"></a>


---

#### TipoRedeCursoDagua

int:
0 - No.
1 - Water source.
2 - Main course.
3 - Afluent.
4 - Sub-afluent.
5 - Other afluent.
6 - Storm drain.
7 - Domestic sewer.
8 - Industrial sewer.
9 - Other.

<a id="models.hidro.Station.TipoRedeEnergetica"></a>


---

#### TipoRedeEnergetica

int: identifies if the station is energy-related type. 0 - No. 1 - Yes.

<a id="models.hidro.Station.TipoRedeEstrategica"></a>


---

#### TipoRedeEstrategica

int: identifies if the station is strategical type. 0 - No. 1 - Yes.

<a id="models.hidro.Station.TipoRedeNavegacao"></a>


---

#### TipoRedeNavegacao

int: identifies if the station is navigational type. 0 - No. 1 - Yes.

<a id="models.hidro.Station.TipoRedeQualAgua"></a>


---

#### TipoRedeQualAgua

int:
0 - No.
1 - Special.
2 - Freshwater class 1
3 - Freshwater class 2
4 - Freshwater class 3
5 - Freshwater class 4
6 - Salt water (1)
7 - Salt water (2)
8 - Brackish water (1)
9 - Brackish water (2)
10 - No classification.

<a id="models.hidro.Station.TipoRedeSedimentos"></a>


---

#### TipoRedeSedimentos

int: identifies if the station is sediment type. 0 - No. 1 - Yes.

<a id="models.hidro.Station.BaciaCodigo"></a>


---

#### BaciaCodigo

int: identifier of the basin where is the station.

<a id="models.hidro.Station.Codigo"></a>


---

#### Codigo

int: unique identifier of the station.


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

