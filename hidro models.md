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

<a id="models.hidro.Station.PeriodoDescLiquidaFim"></a>


---

#### PeriodoDescLiquidaFim

datetime: final date of observation of discharge flow on the station.

<a id="models.hidro.Station.PeriodoDescLiquidaInicio"></a>


---

#### PeriodoDescLiquidaInicio

datetime: final date of observation of discharge flow on the station.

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

<a id="models.hidro.Station.EstadoSigla"></a>


---

#### EstadoSigla

string: identifier of the state which the station is located.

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

<a id="models.hidro.Rain.Data"></a>


---

#### Data

datetime: date of measurements.

<a id="models.hidro.Rain.DiaMaxima"></a>


---

#### DiaMaxima

int: day where rained most.

<a id="models.hidro.Rain.Maxima"></a>


---

#### Maxima

float: maximum value of rain in the month

<a id="models.hidro.Rain.MaximaStatus"></a>


---

#### MaximaStatus

int: indicate availability, precision and reliability of maximum value.
0 - No value.
1 - Real value.
2 - Estimated value.
3 - Doubtful value.
4 - Accumulated value.

<a id="models.hidro.Rain.NivelConsistencia"></a>


---

#### NivelConsistencia

int: indicate the consistency of the registrie.
0 - Brute.
1 - Consisted.

<a id="models.hidro.Rain.NumDiasDeChuva"></a>


---

#### NumDiasDeChuva

int: number of days that rained in the month.

<a id="models.hidro.Rain.NumDiasDeChuvaStatus"></a>


---

#### NumDiasDeChuvaStatus

int: indicate availability, precision and reliability of rain days.
0 - No value.
1 - Real value.
2 - Estimated value.
3 - Doubtful value.
4 - Accumulated value.

<a id="models.hidro.Rain.TipoMedicaoChuvas"></a>


---

#### TipoMedicaoChuvas

int: indicates the measurement procedure.
1 - Pluviometry.
2 - Pluviograph.
3 - Data logger.

<a id="models.hidro.Rain.Total"></a>


---

#### Total

float: total value of rain in month.

<a id="models.hidro.Rain.TotalAnual"></a>


---

#### TotalAnual

float: total vazlue of rain in the year.

<a id="models.hidro.Rain.TotalAnualStatus"></a>


---

#### TotalAnualStatus

int: indicate availability, precision and reliability of total year value of rain.
0 - No value.
1 - Real value.
2 - Estimated value.
3 - Doubtful value.
4 - Accumulated value.

<a id="models.hidro.Rain.TotalStatus"></a>


---

#### TotalStatus

int: indicate availability, precision and reliability of month value of rain.
0 - No value.
1 - Real value.
2 - Estimated value.
3 - Doubtful value.
4 - Accumulated value.

<a id="models.hidro.Rain.EstacaoCodigo"></a>


---

#### EstacaoCodigo

int: station code indifier of the registrie.


---

<a id="models.hidro.DischargeMeasurement"></a>

## DischargeMeasurement Objects

```python
class DischargeMeasurement(HidroBaseModel)
```

Database model for storing Discharge Measurements summary data.

<a id="models.hidro.DischargeMeasurement.AreaMolhada"></a>


---

#### AreaMolhada

float: wet area of measurement.

<a id="models.hidro.DischargeMeasurement.Cota"></a>


---

#### Cota

float: associated stage value of the discharge flow measurement.

<a id="models.hidro.DischargeMeasurement.Data"></a>


---

#### Data

datetime: date of measurements.

<a id="models.hidro.DischargeMeasurement.Largura"></a>


---

#### Largura

float: width of measurement.

<a id="models.hidro.DischargeMeasurement.NivelConsistencia"></a>


---

#### NivelConsistencia

int: indicate the consistency of the registrie.
0 - Brute.
1 - Consisted.

<a id="models.hidro.DischargeMeasurement.Profundidade"></a>


---

#### Profundidade

float: depth of measurement.

<a id="models.hidro.DischargeMeasurement.Vazao"></a>


---

#### Vazao

float: measured flow rate.

<a id="models.hidro.DischargeMeasurement.VelMedia"></a>


---

#### VelMedia

float: average speed of the measurement.

<a id="models.hidro.DischargeMeasurement.EstacaoCodigo"></a>


---

#### EstacaoCodigo

int: station code indifier of the registrie.


---

<a id="models.hidro.Sediments"></a>

## Sediments Objects

```python
class Sediments(HidroBaseModel)
```

Database model for storing Sediments data.

<a id="models.hidro.Sediments.AreaMolhada"></a>


---

#### AreaMolhada

float: wet area of corresponding discharge flow measurement.

<a id="models.hidro.Sediments.ConcentracaoMatSuspensao"></a>


---

#### ConcentracaoMatSuspensao

float: quantity of sediments by water volume (mg/1) measured in a determinated section of a river.

<a id="models.hidro.Sediments.ConcentracaoDaAmostraExtra"></a>


---

#### ConcentracaoDaAmostraExtra

float: quantity of sediments by water volume (mg/1) measured in a determinated section of a river.

<a id="models.hidro.Sediments.CondutividadeEletrica"></a>


---

#### CondutividadeEletrica

float: uS/cm at 20 celsius.

<a id="models.hidro.Sediments.Cota"></a>


---

#### Cota

float: associated stage of the corresponding discharge flow measurement.

<a id="models.hidro.Sediments.CotaDeMedicao"></a>


---

#### CotaDeMedicao

float: associated stage of the corresponding discharge flow measurement.

<a id="models.hidro.Sediments.Data"></a>


---

#### Data

datetime: date of measurements.

<a id="models.hidro.Sediments.DataLiq"></a>


---

#### DataLiq

datetime: date of corresponding discharge flow measurement.

<a id="models.hidro.Sediments.Largura"></a>


---

#### Largura

float: width of the measurement.

<a id="models.hidro.Sediments.NivelConsistencia"></a>


---

#### NivelConsistencia

int: indicate the consistency of the registrie.
0 - Brute.
1 - Consisted.

<a id="models.hidro.Sediments.NumMedicao"></a>


---

#### NumMedicao

int: number of measurement of sediments.

<a id="models.hidro.Sediments.NumMedicaoLiq"></a>


---

#### NumMedicaoLiq

int: number of corresponding discharge flow measurement.

<a id="models.hidro.Sediments.Observacoes"></a>


---

#### Observacoes

string: observations of the measurement.

<a id="models.hidro.Sediments.TemperaturaDaAgua"></a>


---

#### TemperaturaDaAgua

float: temperature of the water in Celsius measured with manual thermometer
in contact with water sample in situ.

<a id="models.hidro.Sediments.Vazao"></a>


---

#### Vazao

float: associated flow of the corresponding discharge flow measurement.

<a id="models.hidro.Sediments.Velmedia"></a>


---

#### Velmedia

float: average speed of the corresponding discharge flow measurement.

<a id="models.hidro.Sediments.EstacaoCodigo"></a>


---

#### EstacaoCodigo

int: station code indifier of the registrie.


---

<a id="models.hidro.Stage"></a>

## Stage Objects

```python
class Stage(HidroBaseModel)
```

Database model for storing Stage data.

<a id="models.hidro.Stage.Data"></a>


---

#### Data

datetime: date of measurements.

<a id="models.hidro.Stage.DiaMaxima"></a>


---

#### DiaMaxima

int: day with maximum measured stage value.

<a id="models.hidro.Stage.DiaMinima"></a>


---

#### DiaMinima

int: day with minimum measured stage value.

<a id="models.hidro.Stage.Maxima"></a>


---

#### Maxima

float: maximum measured stage value in the month.

<a id="models.hidro.Stage.MaximaStatus"></a>


---

#### MaximaStatus

int: indicate availability, precision and reliability of maximum value.
0 - No value.
1 - Real value.
2 - Estimated value.
3 - Doubtful value.
4 - Dry spell.

<a id="models.hidro.Stage.Media"></a>


---

#### Media

float: average measured stage value in the month.

<a id="models.hidro.Stage.MediaAnual"></a>


---

#### MediaAnual

float: average measured stage value in the year.

<a id="models.hidro.Stage.MediaAnualStatus"></a>


---

#### MediaAnualStatus

int: indicate availability, precision and reliability of year average value.
0 - No value.
1 - Real value.
2 - Estimated value.
3 - Doubtful value.
4 - Dry spell.

<a id="models.hidro.Stage.MediaStatus"></a>


---

#### MediaStatus

int: indicate availability, precision and reliability of average value.
0 - No value.
1 - Real value.
2 - Estimated value.
3 - Doubtful value.
4 - Dry spell.

<a id="models.hidro.Stage.MediaDiaria"></a>


---

#### MediaDiaria

int: indicates if the measurement is a daily average or snapshot.
1 - Snapshot.
2 - Daily average.

<a id="models.hidro.Stage.Minima"></a>


---

#### Minima

float: minimum measured stage value in the month.

<a id="models.hidro.Stage.MinimaStatus"></a>


---

#### MinimaStatus

int: indicate availability, precision and reliability of minimum value.
0 - No value.
1 - Real value.
2 - Estimated value.
3 - Doubtful value.
4 - Dry spell.

<a id="models.hidro.Stage.TipoMedicaoCotas"></a>


---

#### TipoMedicaoCotas

int: indicates measurement procedure.
1 - Scale.
2 - Linigraph.
3 - Data logger.

<a id="models.hidro.Stage.EstacaoCodigo"></a>


---

#### EstacaoCodigo

int: station code indifier of the registrie.

<a id="models.hidro.Stage.NivelConsistencia"></a>


---

#### NivelConsistencia

int: indicate the consistency of the registrie.
0 - Brute.
1 - Consisted.


---

<a id="models.hidro.RatingCurve"></a>

## RatingCurve Objects

```python
class RatingCurve(HidroBaseModel)
```

Database model for storing Rating Curve data.

<a id="models.hidro.RatingCurve.CoefA"></a>


---

#### CoefA

float: coefficient of the exponential equation.

<a id="models.hidro.RatingCurve.CoefH0"></a>


---

#### CoefH0

float: coefficient of the exponential equation.

<a id="models.hidro.RatingCurve.CoefN"></a>


---

#### CoefN

float: coefficient of the exponential equation.

<a id="models.hidro.RatingCurve.CoefA0"></a>


---

#### CoefA0

float: coefficient of the polynomial equation (linear, parabolic or cubic).

<a id="models.hidro.RatingCurve.CoefA1"></a>


---

#### CoefA1

float: coefficient of the polynomial equation (linear, parabolic or cubic).

<a id="models.hidro.RatingCurve.CoefA2"></a>


---

#### CoefA2

float: coefficient of the polynomial equation (linear, parabolic or cubic).

<a id="models.hidro.RatingCurve.CoefA3"></a>


---

#### CoefA3

float: coefficient of the polynomial equation (linear, parabolic or cubic).

<a id="models.hidro.RatingCurve.CotaMaxima"></a>


---

#### CotaMaxima

float: maximum valid stage for the discharge.

<a id="models.hidro.RatingCurve.CotaMinima"></a>


---

#### CotaMinima

float: minimun valid stage for the discharge.

<a id="models.hidro.RatingCurve.NivelConsistencia"></a>


---

#### NivelConsistencia

int: indicate the consistency of the registrie.
0 - Brute.
1 - Consisted.

<a id="models.hidro.RatingCurve.NumeroCurva"></a>


---

#### NumeroCurva

string: number that identifies the discharge, e.g: 1/2, 2/2, 3/4, etc.

<a id="models.hidro.RatingCurve.PeriodoValidadeFim"></a>


---

#### PeriodoValidadeFim

datetime: final date of vality of the discharge.

<a id="models.hidro.RatingCurve.PeriodoValidadeInicio"></a>


---

#### PeriodoValidadeInicio

datetime: Initial date of vality of the discharge.

<a id="models.hidro.RatingCurve.TabelaPassoCota"></a>


---

#### TabelaPassoCota

float: amount to be added incrementally to the minimum quota to obtain
the quotas from the discharge table.

<a id="models.hidro.RatingCurve.TipoCurva"></a>


---

#### TipoCurva

int: indicates whether the curve should be represented by an equation or
by a discharge table.
1 - Equation.
2 - Table.

<a id="models.hidro.RatingCurve.TipoEquacao"></a>


---

#### TipoEquacao

int: Indicates the type of equation that represents the curve (in the case that the
curve is represented by an equation).
1 - Power.
2 - Linear.
3 - Parabolic.
4 - Cubic.

<a id="models.hidro.RatingCurve.EstacaoCodigo"></a>


---

#### EstacaoCodigo

int: station code indifier of the registrie.


---

<a id="models.hidro.WaterQuality"></a>

## WaterQuality Objects

```python
class WaterQuality(HidroBaseModel)
```

Database model for storing Water Quality data.

<a id="models.hidro.WaterQuality.n245T"></a>


---

#### n245T

float: measured levels of 2,4,5-T.

<a id="models.hidro.WaterQuality.n245TP"></a>


---

#### n245TP

float: measured levels of 2,4,5-TP.

<a id="models.hidro.WaterQuality.n246Triclorofenol"></a>


---

#### n246Triclorofenol

float: measured levels of 2,4,6-Trichlorophenol.

<a id="models.hidro.WaterQuality.Acido24Diclorofenoxiacetico"></a>


---

#### Acido24Diclorofenoxiacetico

float: measured levels of 2,4-Dichlorophenoxyacetic acid.

<a id="models.hidro.WaterQuality.Aldrin"></a>


---

#### Aldrin

float: measured levels of Aldrin.

<a id="models.hidro.WaterQuality.AzinfosEtil"></a>


---

#### AzinfosEtil

float: measured levels of Azinphos-ethyl.

<a id="models.hidro.WaterQuality.Benzeno"></a>


---

#### Benzeno

float: measured levels of Benzene.

<a id="models.hidro.WaterQuality.BenzoAPireno"></a>


---

#### BenzoAPireno

float: measured levels of Bezon[a]pyrene.

<a id="models.hidro.WaterQuality.BHC"></a>


---

#### BHC

float: measured levels of BHC.

<a id="models.hidro.WaterQuality.BifenilasPolicloradas"></a>


---

#### BifenilasPolicloradas

float: measured levels of BPC.

<a id="models.hidro.WaterQuality.Escherichia"></a>


---

#### Escherichia

float: measured levels of Escherichia.

<a id="models.hidro.WaterQuality.Carbaril"></a>


---

#### Carbaril

float: measured levels of Carbaryl.

<a id="models.hidro.WaterQuality.Clordano"></a>


---

#### Clordano

float: measured levels of Chlordane.

<a id="models.hidro.WaterQuality.DDEPP"></a>


---

#### DDEPP

float: measured levels of ?.

<a id="models.hidro.WaterQuality.DDT"></a>


---

#### DDT

float: measured levels of DDT.

<a id="models.hidro.WaterQuality.Demeton"></a>


---

#### Demeton

float: measured levels of Demeton.

<a id="models.hidro.WaterQuality.Diazinon"></a>


---

#### Diazinon

float: measured levels of Diazinon.

<a id="models.hidro.WaterQuality.Dieldrin"></a>


---

#### Dieldrin

float: measured levels of Dieldrin.

<a id="models.hidro.WaterQuality.DodecacloroNonacloro"></a>


---

#### DodecacloroNonacloro

float: measured levels of ?.

<a id="models.hidro.WaterQuality.DySystonDisulfton"></a>


---

#### DySystonDisulfton

float: measured levels of Dy-Syston Dissulfoton.

<a id="models.hidro.WaterQuality.Endossulfan"></a>


---

#### Endossulfan

float: measured levels of Endosulfan.

<a id="models.hidro.WaterQuality.FitoplanctonQuantitativo"></a>


---

#### FitoplanctonQuantitativo

float: measured levels of Phytoplankton.

<a id="models.hidro.WaterQuality.Endrin"></a>


---

#### Endrin

float: measured levels of Endrin.

<a id="models.hidro.WaterQuality.EpoxidoHeptacloro"></a>


---

#### EpoxidoHeptacloro

float: measured levels of Heptachlor Epoxide.

<a id="models.hidro.WaterQuality.Ethion"></a>


---

#### Ethion

float: measured levels of Ethion.

<a id="models.hidro.WaterQuality.Gution"></a>


---

#### Gution

float: measured levels of Gution.

<a id="models.hidro.WaterQuality.Heptacloro"></a>


---

#### Heptacloro

float: measured levels of Heptachlor.

<a id="models.hidro.WaterQuality.Lindano"></a>


---

#### Lindano

float: measured levels of Lindane.

<a id="models.hidro.WaterQuality.Malation"></a>


---

#### Malation

float: measured levels of Malathion.

<a id="models.hidro.WaterQuality.MetilParation"></a>


---

#### MetilParation

float: measured levels of Parathion methyl.

<a id="models.hidro.WaterQuality.Metoxicloro"></a>


---

#### Metoxicloro

float: measured levels of Methoxychlor.

<a id="models.hidro.WaterQuality.Paration"></a>


---

#### Paration

float: measured levels of Parathion.

<a id="models.hidro.WaterQuality.FosforoTotal"></a>


---

#### FosforoTotal

float: measured levels of Phosprorus.

<a id="models.hidro.WaterQuality.Pentaclorofenol"></a>


---

#### Pentaclorofenol

float: measured levels of PCP.

<a id="models.hidro.WaterQuality.Phosdrin"></a>


---

#### Phosdrin

float: measured levels of Fosdrin.

<a id="models.hidro.WaterQuality.TetracloretoCarbono"></a>


---

#### TetracloretoCarbono

float: measured levels of Caborn Tetrachloride.

<a id="models.hidro.WaterQuality.Tetracloroeteno"></a>


---

#### Tetracloroeteno

float: measured levels of Tetrachloroethylene.

<a id="models.hidro.WaterQuality.Toxafeno"></a>


---

#### Toxafeno

float: measured levels of Toxaphene.

<a id="models.hidro.WaterQuality.Tricloroeteno"></a>


---

#### Tricloroeteno

float: measured levels of 1,1,2-Trichloroethane.

<a id="models.hidro.WaterQuality.Algas"></a>


---

#### Algas

float: measured levels of Algae.

<a id="models.hidro.WaterQuality.Amoniaco"></a>


---

#### Amoniaco

float: measured levels of Ammonia.

<a id="models.hidro.WaterQuality.BacteriasHeterotroficas"></a>


---

#### BacteriasHeterotroficas

float: measured levels of Heterotroph.

<a id="models.hidro.WaterQuality.CloroResidual"></a>


---

#### CloroResidual

float: measured levels of Chlorine.

<a id="models.hidro.WaterQuality.Nitratos"></a>


---

#### Nitratos

float: measured levels of Nitrates.

<a id="models.hidro.WaterQuality.Colifagos"></a>


---

#### Colifagos

float: measured levels of Coliphage.

<a id="models.hidro.WaterQuality.ContagemBacteriasPlaca"></a>


---

#### ContagemBacteriasPlaca

float: measured levels of ?.

<a id="models.hidro.WaterQuality.EnteroBacteriasPatogenicas"></a>


---

#### EnteroBacteriasPatogenicas

float: measured levels of Enterobacter.

<a id="models.hidro.WaterQuality.Fungos"></a>


---

#### Fungos

float: measured levels of Fungae.

<a id="models.hidro.WaterQuality.NitrogenioAlbuminoide"></a>


---

#### NitrogenioAlbuminoide

float: measured levels of Albuminoid nitrogen.

<a id="models.hidro.WaterQuality.Protozoarios"></a>


---

#### Protozoarios

float: measured levels of protozoa.

<a id="models.hidro.WaterQuality.Salmonelas"></a>


---

#### Salmonelas

float: measured levels of Salmonella.

<a id="models.hidro.WaterQuality.ZooplanctonTotal"></a>


---

#### ZooplanctonTotal

float: measured levels of Zooplankton.

<a id="models.hidro.WaterQuality.NitrogenioAmoniacal"></a>


---

#### NitrogenioAmoniacal

float: measured levels of Ammoniacal Nitrogen.

<a id="models.hidro.WaterQuality.NitrogenioTotal"></a>


---

#### NitrogenioTotal

float: measured levels of Nitrogen.

<a id="models.hidro.WaterQuality.OrtofosfatoTotal"></a>


---

#### OrtofosfatoTotal

float: measured levels of Orthophosphate.

<a id="models.hidro.WaterQuality.OD"></a>


---

#### OD

float: measured levels of OD.

<a id="models.hidro.WaterQuality.pH"></a>


---

#### pH

float: measured levels of pH.

<a id="models.hidro.WaterQuality.SolDissolvidosTotais"></a>


---

#### SolDissolvidosTotais

float: measured levels of dissolved solids.

<a id="models.hidro.WaterQuality.AlcalinidadeTotal"></a>


---

#### AlcalinidadeTotal

float: measured levels of Alkalines.

<a id="models.hidro.WaterQuality.SolSuspensaoTotais"></a>


---

#### SolSuspensaoTotais

float: measured levels of suspended solids.

<a id="models.hidro.WaterQuality.TempAmostra"></a>


---

#### TempAmostra

float: measured levels of sample temperature.

<a id="models.hidro.WaterQuality.TempAr"></a>


---

#### TempAr

float: measured levels of air temperature.

<a id="models.hidro.WaterQuality.Transparencia"></a>


---

#### Transparencia

float: measured levels of water transparecy.

<a id="models.hidro.WaterQuality.Turbidez"></a>


---

#### Turbidez

float: measured levels of water turbity.

<a id="models.hidro.WaterQuality.Acidez"></a>


---

#### Acidez

float: measured levels of water acidity.

<a id="models.hidro.WaterQuality.AlcalinidadeCO3"></a>


---

#### AlcalinidadeCO3

float: measured levels of cabornate ions.

<a id="models.hidro.WaterQuality.AlcalinidadeHCO3"></a>


---

#### AlcalinidadeHCO3

float: measured levels of bicarbonates.

<a id="models.hidro.WaterQuality.AlcalinidadeOH"></a>


---

#### AlcalinidadeOH

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Aluminiodissolvido"></a>


---

#### Aluminiodissolvido

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.CarbonoOrganicoTotal"></a>


---

#### CarbonoOrganicoTotal

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Aluminio"></a>


---

#### Aluminio

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.AmoniaNaoIonizavel"></a>


---

#### AmoniaNaoIonizavel

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Arsenio"></a>


---

#### Arsenio

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Bario"></a>


---

#### Bario

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Berilio"></a>


---

#### Berilio

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.BismutoTotal"></a>


---

#### BismutoTotal

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Borodissolvido"></a>


---

#### Borodissolvido

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Boro"></a>


---

#### Boro

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Cadmio"></a>


---

#### Cadmio

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.CalcioTotal"></a>


---

#### CalcioTotal

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Cloretos"></a>


---

#### Cloretos

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Chumbo"></a>


---

#### Chumbo

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Cianetolivre"></a>


---

#### Cianetolivre

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Cianetos"></a>


---

#### Cianetos

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Cobalto"></a>


---

#### Cobalto

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Cobredissolvido"></a>


---

#### Cobredissolvido

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Cobre"></a>


---

#### Cobre

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.ColiformesFecais"></a>


---

#### ColiformesFecais

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.ColiformesTotais"></a>


---

#### ColiformesTotais

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.CompostosOrganoclorados"></a>


---

#### CompostosOrganoclorados

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.CompostosOrganofosforados"></a>


---

#### CompostosOrganofosforados

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.CondutividadeEletrica"></a>


---

#### CondutividadeEletrica

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Cor"></a>


---

#### Cor

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.CromoHexavalente"></a>


---

#### CromoHexavalente

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.CromoTotal"></a>


---

#### CromoTotal

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.CromoTrivalente"></a>


---

#### CromoTrivalente

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Densidadecianobacterias"></a>


---

#### Densidadecianobacterias

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Detergentes"></a>


---

#### Detergentes

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Dureza"></a>


---

#### Dureza

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Durezamagnesio"></a>


---

#### Durezamagnesio

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.DurezaTotal"></a>


---

#### DurezaTotal

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.ColiformesTermotolerantes"></a>


---

#### ColiformesTermotolerantes

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.EstreptococosFecais"></a>


---

#### EstreptococosFecais

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.FerroDissolvido"></a>


---

#### FerroDissolvido

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.FerroTotal"></a>


---

#### FerroTotal

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Fluoretos"></a>


---

#### Fluoretos

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.FosfatoTotal"></a>


---

#### FosfatoTotal

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Hidrocarbonetos"></a>


---

#### Hidrocarbonetos

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.IndiceFenois"></a>


---

#### IndiceFenois

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.IQA"></a>


---

#### IQA

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Litio"></a>


---

#### Litio

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.CondutividadeEspecifica"></a>


---

#### CondutividadeEspecifica

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.MagnesioTotal"></a>


---

#### MagnesioTotal

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Manganes"></a>


---

#### Manganes

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Mercurio"></a>


---

#### Mercurio

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Niquel"></a>


---

#### Niquel

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Nitritos"></a>


---

#### Nitritos

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.NitrogenioOrganico"></a>


---

#### NitrogenioOrganico

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.NitrogenioTotalKJELDAHL"></a>


---

#### NitrogenioTotalKJELDAHL

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.OleosGraxas"></a>


---

#### OleosGraxas

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.ODsaturacao"></a>


---

#### ODsaturacao

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.PotassioTotal"></a>


---

#### PotassioTotal

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.DBO"></a>


---

#### DBO

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Prata"></a>


---

#### Prata

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.ParametroProfundidade"></a>


---

#### ParametroProfundidade

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Selenio"></a>


---

#### Selenio

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.SilicaDissolvida"></a>


---

#### SilicaDissolvida

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.SodioTotal"></a>


---

#### SodioTotal

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.SolDissolvidosFixos"></a>


---

#### SolDissolvidosFixos

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.SolDissolvidosVolateis"></a>


---

#### SolDissolvidosVolateis

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.SolSuspensaoFixos"></a>


---

#### SolSuspensaoFixos

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.SolSuspensaoVolateis"></a>


---

#### SolSuspensaoVolateis

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.SolFixos"></a>


---

#### SolFixos

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.DescargaLiquida"></a>


---

#### DescargaLiquida

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.SolSedimentaveis"></a>


---

#### SolSedimentaveis

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.SolTotais"></a>


---

#### SolTotais

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.SolVolateis"></a>


---

#### SolVolateis

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Sulfatos"></a>


---

#### Sulfatos

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Sulfetos"></a>


---

#### Sulfetos

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.UranioTotal"></a>


---

#### UranioTotal

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Vanadio"></a>


---

#### Vanadio

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Zinco"></a>


---

#### Zinco

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.n11Dicloroeteno"></a>


---

#### n11Dicloroeteno

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.n12Dicloroetano"></a>


---

#### n12Dicloroetano

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.DQO"></a>


---

#### DQO

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Choveu"></a>


---

#### Choveu

float: measured levels of TODO.

<a id="models.hidro.WaterQuality.Data"></a>


---

#### Data

datetime: date of measurements.

<a id="models.hidro.WaterQuality.NivelConsistencia"></a>


---

#### NivelConsistencia

int: indicate the consistency of the registrie.
0 - Brute.
1 - Consisted.

<a id="models.hidro.WaterQuality.EstacaoCodigo"></a>


---

#### EstacaoCodigo

int: station code indifier of the registrie.


---

<a id="models.hidro.WaterQualityStatus"></a>

## WaterQualityStatus Objects

```python
class WaterQualityStatus(HidroBaseModel)
```

Database model for storing Water Quality Status data.

<a id="models.hidro.WaterQualityStatus.QualAguaID"></a>


---

#### QualAguaID

int: foreign water quality ientifier.


---

<a id="models.hidro.Granulometry"></a>

## Granulometry Objects

```python
class Granulometry(HidroBaseModel)
```

Database model for storing Granulometry data.

<a id="models.hidro.Granulometry.EstacaoCodigo"></a>


---

#### EstacaoCodigo

int: station code indifier of the registrie.

<a id="models.hidro.Granulometry.NivelConsistencia"></a>


---

#### NivelConsistencia

int: indicate the consistency of the registrie.
0 - Brute.
1 - Consisted.

<a id="models.hidro.Granulometry.Data"></a>


---

#### Data

datetime: date of measurements.


---

<a id="models.hidro.CrossSection"></a>

## CrossSection Objects

```python
class CrossSection(HidroBase)
```

Database model for storing Cross Section data.

<a id="models.hidro.CrossSection.EstacaoCodigo"></a>


---

#### EstacaoCodigo

int: station code indifier of the registrie.

<a id="models.hidro.CrossSection.NivelConsistencia"></a>


---

#### NivelConsistencia

int: indicate the consistency of the registrie.
0 - Brute.
1 - Consisted.

<a id="models.hidro.CrossSection.Data"></a>


---

#### Data

datetime: date of measurements.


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

<a id="models.hidro.FlowRate.EstacaoCodigo"></a>


---

#### EstacaoCodigo

int: station code indifier of the registrie.

<a id="models.hidro.FlowRate.NivelConsistencia"></a>


---

#### NivelConsistencia

int: indicate the consistency of the registrie.
0 - Brute.
1 - Consisted.

<a id="models.hidro.FlowRate.Data"></a>


---

#### Data

datetime: date of measurements.

