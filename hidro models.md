# Hidro Models

ORM models for the Hidro database. Field descriptions follow the ANA HIDRO 1.0 data dictionary (Manual do Usuário, Apêndice A) and the ANA Hidro WebServices payloads.

## Contents

**Shared**

- [Shared fields](#shared-fields)

**Reference tables**

- [Bacia](#bacia-basin)
- [SubBacia](#subbacia-subbasin)
- [Entidade](#entidade-entity)
- [Municipio](#municipio-township)
- [Rio](#rio-river)
- [Estado](#estado-state)
- [Estacao](#estacao-station)

**Time-series tables**

- [Chuvas](#chuvas-rain)
- [Cotas](#cotas-stage)
- [Vazoes](#vazoes-flowrate)
- [ResumoDescarga](#resumodescarga-dischargemeasurement)
- [Sedimentos](#sedimentos-sediments)
- [CurvaDescarga](#curvadescarga-ratingcurve)
- [QualAgua](#qualagua-waterquality)
- [QualAguaStatus](#qualaguastatus-waterqualitystatus)
- [Granulometria](#granulometria-granulometry)
- [PerfilTransversal](#perfiltransversal-crosssection)
- [PerfilTransversalVert](#perfiltransversalvert-verticalcrosssection)

## Shared fields

Audit and identity columns inherited by every persisted model.

| Field | Type | Description |
| :--- | :--- | :--- |
| `RegistroID` | `int` | Unique record identifier. |
| `DataIns` | `datetime` | Date of insertion of the record. |
| `DataAlt` | `datetime` | Date of last modification of the record. |

## Reference tables

### Bacia (Basin)

*Model: `Basin` · Table: `Bacia`*

Hydrographic basins.

| Field | Type | Description |
| :--- | :--- | :--- |
| `Nome` | `str` | Name of the hydrographic basin. |
| `Codigo` | `int` | Unique identifier of hydrographic basin. |

### SubBacia (SubBasin)

*Model: `SubBasin` · Table: `SubBacia`*

Hydrographic sub-basins.

| Field | Type | Description |
| :--- | :--- | :--- |
| `Nome` | `str` | Name of the hydrographic sub-basin. |
| `Codigo` | `int` | Unique identifier of hydrographic sub-basin. |
| `BaciaCodigo` | `int` | Identifier of which basin the given sub-basin belongs. |

### Entidade (Entity)

*Model: `Entity` · Table: `Entidade`*

Agencies and entities associated with stations.

| Field | Type | Description |
| :--- | :--- | :--- |
| `Nome` | `str` | Name of the entity. |
| `Sigla` | `str` | Acronym of the entity. |
| `Codigo` | `int` | Unique identifier of the entity. |

### Municipio (Township)

*Model: `Township` · Table: `Municipio`*

Municipalities.

| Field | Type | Description |
| :--- | :--- | :--- |
| `Nome` | `str` | Name of the town. |
| `Codigo` | `int` | Unique identifier of the town on Hidro. |
| `CodigoIBGE` | `int` | Identifier of the town based on IBGE. |

### Rio (River)

*Model: `River` · Table: `Rio`*

Rivers.

| Field | Type | Description |
| :--- | :--- | :--- |
| `Nome` | `str` | The name of the river. |
| `Codigo` | `int` | Unique identifier of the river. |
| `Jurisdicao` | `int` | River jurisdiction.<br>1 - Federal<br>2 - State<br>3 - Undefined. |
| `BaciaCodigo` | `int` | Identifier of which basin the given river belongs. |
| `SubBaciaCodigo` | `int` | Identifier of which sub-basin the given river belongs. |

### Estado (State)

*Model: `State` · Table: `Estado`*

States and other South American countries.

| Field | Type | Description |
| :--- | :--- | :--- |
| `Nome` | `str` | Name of the state. |
| `Sigla` | `str` | Acronym of the state. |
| `Codigo` | `int` | Unique identifier of the state on Hidro. |
| `CodigoIBGE` | `int` | Identifier of the state on IBGE. |

### Estacao (Station)

*Model: `Station` · Table: `Estacao`*

Hydrometeorological stations, including location, operator, observation periods, and network types.

#### Identification

| Field | Type | Description |
| :--- | :--- | :--- |
| `Codigo` | `int` | Unique identifier of the station. |
| `Nome` | `str` | Name of the station. |
| `CodigoAdicional` | `str` | Original or additional identifier of the station. |
| `BaciaCodigo` | `int` | Identifier of the basin where is the station. |
| `SubBaciaCodigo` | `int` | Identifier of the sub-basin where is the station. |
| `RioCodigo` | `int` | Identifier of the river where is the station. |
| `MunicipioCodigo` | `int` | Identifier of the town which the station is located. |
| `EstadoSigla` | `str` | Acronym of the state where the station is located. |

#### Location

| Field | Type | Description |
| :--- | :--- | :--- |
| `Latitude` | `float` | Latitude of the station. |
| `Longitude` | `float` | Longitude of the station. |
| `Altitude` | `float` | Altitude of the station. |
| `AreaDrenagem` | `float` | Drainage area of the station in km2. |

#### Operation

| Field | Type | Description |
| :--- | :--- | :--- |
| `OperadoraCodigo` | `int` | Identifier of the operator of the station. |
| `OperadoraUnidade` | `int` | Code of the operator unity of the station. |
| `OperadoraSubUnidade` | `int` | Identifier of the operator sub-unity of the station. |
| `ResponsavelCodigo` | `int` | Identifier of who owns jurisdiction over the station. |
| `ResponsavelUnidade` | `int` | Identifier of the unity which belongs the station. |
| `Operando` | `int` | Identifies if the station still operating. 0 - No. 1 - Yes. |
| `UltimaAtualizacao` | `datetime` | Date of last alteration of station data. |

#### Observation periods

| Field | Type | Description |
| :--- | :--- | :--- |
| `PeriodoDescLiquidaFim` | `datetime` | Final date of observation of discharge flow on the station. |
| `PeriodoDescLiquidaInicio` | `datetime` | Start date of observation of discharge flow on the station. |
| `PeriodoClimatologicaFim` | `datetime` | Final date of observation of climatology on the station. |
| `PeriodoClimatologicaInicio` | `datetime` | Start date of observation of climatology on the station. |
| `PeriodoEscalaFim` | `datetime` | Final date of observation of scale on the station. |
| `PeriodoEscalaInicio` | `datetime` | Start date of observation of scale the station. |
| `PeriodoPiezometriaFim` | `datetime` | Final date of observation of piezometry on the station. |
| `PeriodoPiezometriaInicio` | `datetime` | Start date of observation of piezometry on the station. |
| `PeriodoPluviometroFim` | `datetime` | Final date of observation of pluviometry on the station. |
| `PeriodoPluviometroInicio` | `datetime` | Start date of observation of pluviometry on the station. |
| `PeriodoQualAguaFim` | `datetime` | Final date of observation of water quality on the station. |
| `PeriodoQualAguaInicio` | `datetime` | Start date of observation of water quality on the station. |
| `PeriodoRegistradorChuvaFim` | `datetime` | Final date of observation of rain on the station. |
| `PeriodoRegistradorChuvaInicio` | `datetime` | Start date of observation of rain on the station. |
| `PeriodoRegistradorNivelFim` | `datetime` | Final date of observation of level registry on the station. |
| `PeriodoRegistradorNivelInicio` | `datetime` | Start date of observation of level registry on the station. |
| `PeriodoSedimentosFim` | `datetime` | Final date of observation of sediments on the station. |
| `PeriodoSedimentosInicio` | `datetime` | Start date of observation of sediments on the station. |
| `PeriodoTanqueEvapoFim` | `datetime` | Final date of observation of tank evaporation on the station. |
| `PeriodoTanqueEvapoInicio` | `datetime` | Start date of observation of tank evaporation on the station. |
| `PeriodoTelemetricaFim` | `datetime` | Final date of observation of telemetry on the station. |
| `PeriodoTelemetricaInicio` | `datetime` | Start date of observation of telemetry on the station. |

#### Station types

| Field | Type | Description |
| :--- | :--- | :--- |
| `TipoEstacaoClimatologica` | `int` | Identifies if the station makes climatological measurements. 0 - No. 1 - Yes. |
| `TipoEstacaoDescLiquida` | `int` | Identifies if the station makes discharge flow measurements. 0 - No. 1 - Yes. |
| `TipoEstacao` | `int` | Type of the station. 1 - Fluviometric. 2 - Pluviometric. |
| `TipoEstacaoEscala` | `int` | Identifies if the station measures stage with scale. 0 - No. 1 - Yes. |
| `TipoEstacaoPiezometria` | `int` | Identifies if the station makes piezometric measurements. 0 - No. 1 - Yes. |
| `TipoEstacaoPluviometro` | `int` | Identifies if the station makes pluviometric measurements. 0 - No. 1 - Yes. |
| `TipoEstacaoQualAgua` | `int` | Identifies if the station makes water quality measurements. 0 - No. 1 - Yes. |
| `TipoEstacaoRegistradorChuva` | `int` | Identifies if the station measures rainfall with a rain recorder. 0 - No. 1 - Yes. |
| `TipoEstacaoRegistradorNivel` | `int` | Identifies if the station measures stage with a level recorder. 0 - No. 1 - Yes. |
| `TipoEstacaoSedimentos` | `int` | Identifies if the station makes sediments measurements. 0 - No. 1 - Yes. |
| `TipoEstacaoTanqueEvapo` | `int` | Identifies if the station makes tank evaporation measurements. 0 - No. 1 - Yes. |
| `TipoEstacaoTelemetrica` | `int` | Identifies if the station makes telemetric measurements. 0 - No. 1 - Yes. |

#### Network types

| Field | Type | Description |
| :--- | :--- | :--- |
| `TipoRedeBasica` | `int` | Identifies if the station is basic type. 0 - No. 1 - Yes. |
| `TipoRedeCaptacao` | `int` | Identifies if the station has captation.<br>0 - No.<br>1 - Domestic use.<br>2 - Industrial use.<br>3 - Irrigation use.<br>4 - Recreational use.<br>5 - Fish farming.<br>6 - Generation.<br>7 - General. |
| `TipoRedeClasseVazao` | `int` | 0 - No.<br>1 - Observated flow rate.<br>2 - Natural flow rate.<br>3 - Equivalent flow rate.<br>4 - Turbinated flow rate.<br>5 - Poured flow rate.<br>6 - Afluent flow rate.<br>7 - Bottom flow rate. |
| `TipoRedeCursoDagua` | `int` | 0 - No.<br>1 - Water source.<br>2 - Main course.<br>3 - Afluent.<br>4 - Sub-afluent.<br>5 - Other afluent.<br>6 - Storm drain.<br>7 - Domestic sewer.<br>8 - Industrial sewer.<br>9 - Other. |
| `TipoRedeEnergetica` | `int` | Identifies if the station is energy-related type. 0 - No. 1 - Yes. |
| `TipoRedeEstrategica` | `int` | Identifies if the station is strategical type. 0 - No. 1 - Yes. |
| `TipoRedeNavegacao` | `int` | Identifies if the station is navigational type. 0 - No. 1 - Yes. |
| `TipoRedeQualAgua` | `int` | 0 - No.<br>1 - Special.<br>2 - Freshwater class 1<br>3 - Freshwater class 2<br>4 - Freshwater class 3<br>5 - Freshwater class 4<br>6 - Salt water (1)<br>7 - Salt water (2)<br>8 - Brackish water (1)<br>9 - Brackish water (2)<br>10 - No classification. |
| `TipoRedeSedimentos` | `int` | Identifies if the station is sediment type. 0 - No. 1 - Yes. |

## Time-series tables

### Chuvas (Rain)

*Model: `Rain` · Table: `Chuvas`*

Monthly rainfall records with daily totals and status flags.

| Field | Type | Description |
| :--- | :--- | :--- |
| `Data` | `datetime` | Date of measurements. |
| `DiaMaxima` | `int` | Day where rained most. |
| `Maxima` | `float` | Maximum daily rainfall in the month (mm). |
| `MaximaStatus` | `int` | Indicate availability, precision and reliability of maximum value.<br>0 - No value.<br>1 - Real value.<br>2 - Estimated value.<br>3 - Doubtful value.<br>4 - Accumulated value. |
| `NivelConsistencia` | `int` | Indicates the consistency of the record.<br>0 - Raw.<br>1 - Consisted. |
| `NumDiasDeChuva` | `int` | Number of rainy days in the month. |
| `NumDiasDeChuvaStatus` | `int` | Indicate availability, precision and reliability of rain days.<br>0 - No value.<br>1 - Real value.<br>2 - Estimated value.<br>3 - Doubtful value.<br>4 - Accumulated value. |
| `TipoMedicaoChuvas` | `int` | Indicates the measurement procedure.<br>1 - Pluviometry.<br>2 - Pluviograph.<br>3 - Data logger. |
| `Total` | `float` | Total rainfall in the month (mm). |
| `TotalAnual` | `float` | Total rainfall in the year (mm). |
| `TotalAnualStatus` | `int` | Indicate availability, precision and reliability of total year value of rain.<br>0 - No value.<br>1 - Real value.<br>2 - Estimated value.<br>3 - Doubtful value.<br>4 - Accumulated value. |
| `TotalStatus` | `int` | Indicate availability, precision and reliability of month value of rain.<br>0 - No value.<br>1 - Real value.<br>2 - Estimated value.<br>3 - Doubtful value.<br>4 - Accumulated value. |
| `EstacaoCodigo` | `int` | Station code identifier of the record. |

#### Generated columns

| Field | Type | Description |
| :--- | :--- | :--- |
| `Chuva01`..`Chuva31` | `float` | Daily rainfall for days 1–31 of the month (mm). |
| `Chuva01Status`..`Chuva31Status` | `int` | Status flag for each daily rainfall value. |

### Cotas (Stage)

*Model: `Stage` · Table: `Cotas`*

Monthly stage (water-level) records with daily values and status flags.

| Field | Type | Description |
| :--- | :--- | :--- |
| `Data` | `datetime` | Date of measurements. |
| `DiaMaxima` | `int` | Day with maximum measured stage value. |
| `DiaMinima` | `int` | Day with minimum measured stage value. |
| `Maxima` | `float` | Maximum measured stage value in the month. |
| `MaximaStatus` | `int` | Indicate availability, precision and reliability of the value.<br>0 - No value.<br>1 - Real value.<br>2 - Estimated value.<br>3 - Doubtful value.<br>4 - Dry gauge. |
| `Media` | `float` | Average measured stage value in the month. |
| `MediaAnual` | `float` | Average measured stage value in the year. |
| `MediaAnualStatus` | `int` | Indicate availability, precision and reliability of the value.<br>0 - No value.<br>1 - Real value.<br>2 - Estimated value.<br>3 - Doubtful value.<br>4 - Dry gauge. |
| `MediaStatus` | `int` | Indicate availability, precision and reliability of the value.<br>0 - No value.<br>1 - Real value.<br>2 - Estimated value.<br>3 - Doubtful value.<br>4 - Dry gauge. |
| `MediaDiaria` | `int` | Indicates whether the measurement is a daily average.<br>0 - No (instantaneous).<br>1 - Yes (daily average). |
| `Minima` | `float` | Minimum measured stage value in the month. |
| `MinimaStatus` | `int` | Indicate availability, precision and reliability of the value.<br>0 - No value.<br>1 - Real value.<br>2 - Estimated value.<br>3 - Doubtful value.<br>4 - Dry gauge. |
| `TipoMedicaoCotas` | `int` | Indicates measurement procedure.<br>1 - Scale.<br>2 - Linigraph.<br>3 - Data logger. |
| `EstacaoCodigo` | `int` | Station code identifier of the record. |
| `NivelConsistencia` | `int` | Indicates the consistency of the record.<br>0 - Raw.<br>1 - Consisted. |

#### Generated columns

| Field | Type | Description |
| :--- | :--- | :--- |
| `Cota01`..`Cota31` | `float` | Daily stage for days 1–31 of the month (cm). |
| `Cota01Status`..`Cota31Status` | `int` | Status flag for each daily stage value. |

### Vazoes (FlowRate)

*Model: `FlowRate` · Table: `Vazoes`*

Monthly flow-rate records with daily values and status flags.

| Field | Type | Description |
| :--- | :--- | :--- |
| `EstacaoCodigo` | `int` | Station code identifier of the record. |
| `NivelConsistencia` | `int` | Indicates the consistency of the record.<br>0 - Raw.<br>1 - Consisted. |
| `Data` | `datetime` | Date of measurements. |
| `MediaDiaria` | `int` | Indicates whether the measurement is a daily average.<br>0 - No (instantaneous).<br>1 - Yes (daily average). |
| `MetodoObtencaoVazoes` | `int` | Indicates how the flow rate was obtained.<br>1 - Rating curve.<br>2 - Transfer.<br>3 - Sum.<br>4 - ADCP. |
| `Maxima` | `float` | Maximum flow rate in the month (m3/s). |
| `Minima` | `float` | Minimum flow rate in the month (m3/s). |
| `Media` | `float` | Average flow rate in the month (m3/s). |
| `DiaMaxima` | `int` | Day of the month when the maximum flow rate occurred. |
| `DiaMinima` | `int` | Day of the month when the minimum flow rate occurred. |
| `MaximaStatus` | `int` | Indicate availability, precision and reliability of the value.<br>0 - No value.<br>1 - Real value.<br>2 - Estimated value.<br>3 - Doubtful value.<br>4 - Dry gauge. |
| `MinimaStatus` | `int` | Indicate availability, precision and reliability of the value.<br>0 - No value.<br>1 - Real value.<br>2 - Estimated value.<br>3 - Doubtful value.<br>4 - Dry gauge. |
| `MediaStatus` | `int` | Indicate availability, precision and reliability of the value.<br>0 - No value.<br>1 - Real value.<br>2 - Estimated value.<br>3 - Doubtful value.<br>4 - Dry gauge. |
| `MediaAnual` | `float` | Average flow rate in the year (m3/s). |
| `MediaAnualStatus` | `int` | Indicate availability, precision and reliability of the value.<br>0 - No value.<br>1 - Real value.<br>2 - Estimated value.<br>3 - Doubtful value.<br>4 - Dry gauge. |

#### Generated columns

| Field | Type | Description |
| :--- | :--- | :--- |
| `Vazao01`..`Vazao31` | `float` | Daily flow rate for days 1–31 of the month (m3/s). |
| `Vazao01Status`..`Vazao31Status` | `int` | Status flag for each daily flow-rate value. |

### ResumoDescarga (DischargeMeasurement)

*Model: `DischargeMeasurement` · Table: `ResumoDescarga`*

Liquid-discharge measurement summaries.

| Field | Type | Description |
| :--- | :--- | :--- |
| `AreaMolhada` | `float` | Wet area of the measurement (m2). |
| `Cota` | `float` | Stage associated with the discharge measurement (cm). |
| `Data` | `datetime` | Date of the measurement. |
| `Largura` | `float` | Width of the measurement (m). |
| `NivelConsistencia` | `int` | Indicates the consistency of the record.<br>0 - Raw.<br>1 - Consisted. |
| `Profundidade` | `float` | Depth of the measurement (m). |
| `Vazao` | `float` | Measured flow rate (m3/s). |
| `VelMedia` | `float` | Mean velocity of the measurement (m/s). |
| `EstacaoCodigo` | `int` | Station code identifier of the record. |

### Sedimentos (Sediments)

*Model: `Sediments` · Table: `Sedimentos`*

Sediment measurements and their corresponding liquid-discharge data.

| Field | Type | Description |
| :--- | :--- | :--- |
| `AreaMolhada` | `float` | Wet area of the corresponding discharge measurement (m2). |
| `ConcentracaoMatSuspensao` | `float` | Sediment concentration by water volume (mg/l) measured in a determined cross-section of a river. |
| `ConcentracaoDaAmostraExtra` | `float` | Sediment concentration of the extra sample (mg/l) measured in a determined cross-section of a river. |
| `CondutividadeEletrica` | `float` | Electrical conductivity (uS/cm at 20 C). |
| `Cota` | `float` | Associated stage of the corresponding discharge flow measurement (cm). |
| `CotaDeMedicao` | `float` | Stage at the sediment sampling cross-section (cm). |
| `Data` | `datetime` | Date of the sediment measurement. |
| `DataLiq` | `datetime` | Date of the corresponding liquid discharge measurement. |
| `Largura` | `float` | Width of the measurement (m). |
| `NivelConsistencia` | `int` | Indicates the consistency of the record.<br>0 - Raw.<br>1 - Consisted. |
| `NumMedicao` | `int` | Sediment measurement number. |
| `NumMedicaoLiq` | `int` | Number of the corresponding liquid discharge measurement. |
| `Observacoes` | `str` | Observations about the measurement. |
| `TemperaturaDaAgua` | `float` | Temperature of the water in Celsius measured with manual thermometer<br>in contact with water sample in situ. |
| `Vazao` | `float` | Flow of the corresponding liquid discharge measurement (m3/s). |
| `Velmedia` | `float` | Mean velocity of the corresponding liquid discharge measurement (m/s). |
| `EstacaoCodigo` | `int` | Station code identifier of the record. |

### CurvaDescarga (RatingCurve)

*Model: `RatingCurve` · Table: `CurvaDescarga`*

Stage-discharge rating curves, equations, and validity periods.

| Field | Type | Description |
| :--- | :--- | :--- |
| `CoefA` | `float` | Coefficient of the exponential equation. |
| `CoefH0` | `float` | Coefficient of the exponential equation. |
| `CoefN` | `float` | Coefficient of the exponential equation. |
| `CoefA0` | `float` | Coefficient of the polynomial equation (linear, parabolic or cubic). |
| `CoefA1` | `float` | Coefficient of the polynomial equation (linear, parabolic or cubic). |
| `CoefA2` | `float` | Coefficient of the polynomial equation (linear, parabolic or cubic). |
| `CoefA3` | `float` | Coefficient of the polynomial equation (linear, parabolic or cubic). |
| `CotaMaxima` | `float` | Maximum stage valid for the rating curve (cm). |
| `CotaMinima` | `float` | Minimum stage valid for the rating curve (cm). |
| `NivelConsistencia` | `int` | Indicates the consistency of the record.<br>0 - Raw.<br>1 - Consisted. |
| `NumeroCurva` | `str` | Number that identifies the rating curve, e.g. 1/2, 2/2, 3/4. |
| `PeriodoValidadeFim` | `datetime` | Final date of validity of the rating curve. |
| `PeriodoValidadeInicio` | `datetime` | Initial date of validity of the rating curve. |
| `TabelaPassoCota` | `float` | Amount to be added incrementally to the minimum stage to obtain<br>the stages from the rating curve table (cm). |
| `TipoCurva` | `int` | Indicates whether the curve should be represented by an equation or<br>by a discharge table.<br>1 - Equation.<br>2 - Table. |
| `TipoEquacao` | `int` | Indicates the type of equation that represents the curve (in the case that the<br>curve is represented by an equation).<br>1 - Power.<br>2 - Linear.<br>3 - Parabolic.<br>4 - Cubic. |
| `EstacaoCodigo` | `int` | Station code identifier of the record. |

### QualAgua (WaterQuality)

*Model: `WaterQuality` · Table: `QualAgua`*

Water-quality measurements. Parameter columns follow the ANA codes; status flags are stored in QualAguaStatus.

#### Measurement metadata

| Field | Type | Description |
| :--- | :--- | :--- |
| `Data` | `datetime` | Date of measurements. |
| `NivelConsistencia` | `int` | Indicates the consistency of the record.<br>0 - Raw.<br>1 - Consisted. |
| `NumMedicao` | `int` | Water-quality measurement number (1-9999). |
| `EstacaoCodigo` | `int` | Station code identifier of the record. |
| `Choveu` | `int` | Indicates whether it rained during the measurement.<br>0 - No.<br>1 - Yes. |
| `PosHorizColeta` | `int` | Horizontal sampling position.<br>1 - Right bank.<br>2 - Centre.<br>3 - Left bank.<br>4 - Composite.<br>5 - Extra.<br>6 - Undefined.<br>7 - Surface.<br>8 - Integrated.<br>9 - 40%.<br>10 - 50%. |
| `PosVertColeta` | `int` | Vertical sampling position.<br>1 - Undefined.<br>2 - Surface.<br>3 - Integrated.<br>4 - Bottom.<br>5 - 20%.<br>6 - 40%.<br>7 - 50%.<br>8 - 60%.<br>9 - 70%.<br>10 - 80%. |
| `Profundidade` | `float` | Measurement depth (m). |

#### Water-quality parameters

<details>
<summary><strong>Show 145 fields</strong></summary>

| Field | Type | Description |
| :--- | :--- | :--- |
| `n245T` | `float` | Measured concentration of 2,4,5-T (mg/l). |
| `n245TP` | `float` | Measured concentration of 2,4,5-TP (mg/l). |
| `n246Triclorofenol` | `float` | Measured concentration of 2,4,6-trichlorophenol (mg/l). |
| `Acido24Diclorofenoxiacetico` | `float` | Measured concentration of 2,4-dichlorophenoxyacetic acid (mg/l). |
| `Aldrin` | `float` | Measured concentration of aldrin (mg/l). |
| `AzinfosEtil` | `float` | Measured concentration of azinphos-ethyl (mg/l). |
| `Benzeno` | `float` | Measured concentration of benzene (mg/l). |
| `BenzoAPireno` | `float` | Measured concentration of benzo[a]pyrene (mg/l). |
| `BHC` | `float` | Measured concentration of BHC (mg/l). |
| `BifenilasPolicloradas` | `float` | Measured concentration of polychlorinated biphenyls (PCBs) (mg/l). |
| `Escherichia` | `float` | Measured count of Escherichia coli (UFC/100 ml). |
| `Carbaril` | `float` | Measured concentration of carbaryl (mg/l). |
| `Clordano` | `float` | Measured concentration of chlordane (mg/l). |
| `DDEPP` | `float` | Measured concentration of DDE/DDD (DDEPP) (mg/l). |
| `DDT` | `float` | Measured concentration of DDT (mg/l). |
| `Demeton` | `float` | Measured concentration of demeton (mg/l). |
| `Diazinon` | `float` | Measured concentration of diazinon (mg/l). |
| `Dieldrin` | `float` | Measured concentration of dieldrin (mg/l). |
| `DodecacloroNonacloro` | `float` | Measured concentration of dodecachlor + nonachlor (mg/l). |
| `DySystonDisulfton` | `float` | Measured concentration of disulfoton (mg/l). |
| `Endossulfan` | `float` | Measured concentration of endosulfan (mg/l). |
| `FitoplanctonQuantitativo` | `float` | Quantitative phytoplankton count (cells/100 ml). |
| `Endrin` | `float` | Measured concentration of endrin (mg/l). |
| `EpoxidoHeptacloro` | `float` | Measured concentration of heptachlor epoxide (mg/l). |
| `Ethion` | `float` | Measured concentration of ethion (mg/l). |
| `Gution` | `float` | Measured concentration of guthion (mg/l). |
| `Heptacloro` | `float` | Measured concentration of heptachlor (mg/l). |
| `Lindano` | `float` | Measured concentration of lindane (mg/l). |
| `Malation` | `float` | Measured concentration of malathion (mg/l). |
| `MetilParation` | `float` | Measured concentration of methyl parathion (mg/l). |
| `Metoxicloro` | `float` | Measured concentration of methoxychlor (mg/l). |
| `Paration` | `float` | Measured concentration of parathion (mg/l). |
| `FosforoTotal` | `float` | Measured concentration of total phosphorus (mg/l P). |
| `Pentaclorofenol` | `float` | Measured concentration of pentachlorophenol (mg/l). |
| `Phosdrin` | `float` | Measured concentration of mevinphos (phosdrin) (mg/l). |
| `TetracloretoCarbono` | `float` | Measured concentration of carbon tetrachloride (mg/l). |
| `Tetracloroeteno` | `float` | Measured concentration of tetrachloroethene (mg/l). |
| `Toxafeno` | `float` | Measured concentration of toxaphene (mg/l). |
| `Tricloroeteno` | `float` | Measured concentration of trichloroethene (mg/l). |
| `Algas` | `float` | Measured algae count (UPA/ml). |
| `Amoniaco` | `float` | Measured concentration of ammonia (mg/l N). |
| `BacteriasHeterotroficas` | `float` | Measured count of heterotrophic bacteria (UFC/ml). |
| `CloroResidual` | `float` | Measured concentration of residual chlorine (mg/l Cl). |
| `Nitratos` | `float` | Measured concentration of nitrates (mg/l N). |
| `Colifagos` | `float` | Measured count of coliphages (NMP/100 ml). |
| `ContagemBacteriasPlaca` | `float` | Plate bacteria count (UFC/ml). |
| `EnteroBacteriasPatogenicas` | `float` | Measured count of pathogenic enterobacteria (org/ml). |
| `Fungos` | `float` | Measured fungi count (UFC/ml). |
| `NitrogenioAlbuminoide` | `float` | Measured concentration of albuminoid nitrogen (mg/l). |
| `Protozoarios` | `float` | Measured protozoa count (org/ml). |
| `Salmonelas` | `float` | Measured count of salmonella (NMP/ml). |
| `ZooplanctonTotal` | `float` | Total zooplankton count (org/ml). |
| `NitrogenioAmoniacal` | `float` | Measured concentration of ammoniacal nitrogen (mg/l N). |
| `NitrogenioTotal` | `float` | Measured concentration of total nitrogen (mg/l N). |
| `OrtofosfatoTotal` | `float` | Measured concentration of total orthophosphate (mg/l PO4). |
| `OD` | `float` | Measured concentration of dissolved oxygen (mg/l O2). |
| `pH` | `float` | Measured pH. |
| `SolDissolvidosTotais` | `float` | Measured concentration of total dissolved solids (mg/l). |
| `AlcalinidadeTotal` | `float` | Measured total alkalinity (mg/l CaCO3). |
| `SolSuspensaoTotais` | `float` | Measured concentration of total suspended solids (mg/l). |
| `TempAmostra` | `float` | Measured sample temperature (C). |
| `TempAr` | `float` | Measured air temperature (C). |
| `Transparencia` | `float` | Measured water transparency (m). |
| `Turbidez` | `float` | Measured water turbidity (FTU). |
| `Acidez` | `float` | Measured water acidity (mg/l CaCO3). |
| `AlcalinidadeCO3` | `float` | Measured carbonate alkalinity (mg/l). |
| `AlcalinidadeHCO3` | `float` | Measured bicarbonate alkalinity (mg/l). |
| `AlcalinidadeOH` | `float` | Measured hydroxide alkalinity (mg/l). |
| `Aluminiodissolvido` | `float` | Measured concentration of dissolved aluminium (mg/l). |
| `CarbonoOrganicoTotal` | `float` | Measured concentration of total organic carbon (mg/l C). |
| `Aluminio` | `float` | Measured concentration of aluminium (mg/l Al). |
| `AmoniaNaoIonizavel` | `float` | Measured concentration of un-ionized ammonia (mg/l N). |
| `Arsenio` | `float` | Measured concentration of arsenic (mg/l As). |
| `Bario` | `float` | Measured concentration of barium (mg/l Ba). |
| `Berilio` | `float` | Measured concentration of beryllium (mg/l Be). |
| `BismutoTotal` | `float` | Measured concentration of total bismuth (mg/l Bi). |
| `Borodissolvido` | `float` | Measured concentration of dissolved boron (mg/l). |
| `Boro` | `float` | Measured concentration of boron (mg/l B). |
| `Cadmio` | `float` | Measured concentration of cadmium (mg/l Cd). |
| `CalcioTotal` | `float` | Measured concentration of total calcium (mg/l Ca). |
| `Cloretos` | `float` | Measured concentration of chlorides (mg/l Cl). |
| `Chumbo` | `float` | Measured concentration of lead (mg/l Pb). |
| `Cianetolivre` | `float` | Measured concentration of free cyanide (mg/l). |
| `Cianetos` | `float` | Measured concentration of cyanides (mg/l CN). |
| `Cobalto` | `float` | Measured concentration of cobalt (mg/l Co). |
| `Cobredissolvido` | `float` | Measured concentration of dissolved copper (mg/l). |
| `Cobre` | `float` | Measured concentration of copper (mg/l Cu). |
| `ColiformesFecais` | `float` | Measured count of fecal coliforms (NMP/100 ml). |
| `ColiformesTotais` | `float` | Measured count of total coliforms (NMP/100 ml). |
| `CompostosOrganoclorados` | `float` | Measured concentration of organochlorine compounds (mg/l). |
| `CompostosOrganofosforados` | `float` | Measured concentration of organophosphorus compounds (mg/l). |
| `CondutividadeEletrica` | `float` | Measured electrical conductivity (uS/cm at 20 C). |
| `Cor` | `float` | Measured colour (mg Pt/Co). |
| `CromoHexavalente` | `float` | Measured concentration of hexavalent chromium (mg/l Cr). |
| `CromoTotal` | `float` | Measured concentration of total chromium (mg/l Cr). |
| `CromoTrivalente` | `float` | Measured concentration of trivalent chromium (mg/l Cr). |
| `Densidadecianobacterias` | `float` | Measured cyanobacteria density (cells/ml). |
| `Detergentes` | `float` | Measured concentration of detergents (mg/l LAS). |
| `Dureza` | `float` | Measured hardness (mg/l). |
| `Durezamagnesio` | `float` | Measured magnesium hardness (mg/l MgCO3). |
| `DurezaTotal` | `float` | Measured total hardness (mg/l CaCO3). |
| `ColiformesTermotolerantes` | `float` | Measured count of thermotolerant coliforms (UFC/100 ml). |
| `EstreptococosFecais` | `float` | Measured count of fecal streptococci (NMP/100 ml). |
| `FerroDissolvido` | `float` | Measured concentration of dissolved iron (mg/l). |
| `FerroTotal` | `float` | Measured concentration of total iron (mg/l Fe). |
| `Fluoretos` | `float` | Measured concentration of fluorides (mg/l F). |
| `FosfatoTotal` | `float` | Measured concentration of total phosphate (mg/l P). |
| `Hidrocarbonetos` | `float` | Measured concentration of hydrocarbons (mg/l). |
| `IndiceFenois` | `float` | Measured phenol index (mg/l C6H5OH). |
| `IQA` | `float` | Water quality index (IQA). |
| `Litio` | `float` | Measured concentration of lithium (mg/l Li). |
| `CondutividadeEspecifica` | `float` | Measured specific conductivity (uS/cm at 25 C). |
| `MagnesioTotal` | `float` | Measured concentration of total magnesium (mg/l Mg). |
| `Manganes` | `float` | Measured concentration of manganese (mg/l Mn). |
| `Mercurio` | `float` | Measured concentration of mercury (mg/l Hg). |
| `Niquel` | `float` | Measured concentration of nickel (mg/l Ni). |
| `Nitritos` | `float` | Measured concentration of nitrites (mg/l N). |
| `NitrogenioOrganico` | `float` | Measured concentration of organic nitrogen (mg/l). |
| `NitrogenioTotalKJELDAHL` | `float` | Measured concentration of total Kjeldahl nitrogen (mg/l N). |
| `OleosGraxas` | `float` | Measured concentration of oils and greases (mg/l). |
| `ODsaturacao` | `float` | Measured dissolved oxygen saturation (%). |
| `PotassioTotal` | `float` | Measured concentration of total potassium (mg/l K). |
| `DBO` | `float` | Measured biochemical oxygen demand (mg/l O2). |
| `Prata` | `float` | Measured concentration of silver (mg/l Ag). |
| `ParametroProfundidade` | `float` | Depth at which the water-quality parameter was measured (m). |
| `Selenio` | `float` | Measured concentration of selenium (mg/l Se). |
| `SilicaDissolvida` | `float` | Measured concentration of dissolved silica (mg/l SiO2). |
| `SodioTotal` | `float` | Measured concentration of total sodium (mg/l Na). |
| `SolDissolvidosFixos` | `float` | Measured concentration of fixed dissolved solids (mg/l at 180 C). |
| `SolDissolvidosVolateis` | `float` | Measured concentration of volatile dissolved solids (mg/l). |
| `SolSuspensaoFixos` | `float` | Measured concentration of fixed suspended solids (mg/l). |
| `SolSuspensaoVolateis` | `float` | Measured concentration of volatile suspended solids (mg/l). |
| `SolFixos` | `float` | Measured concentration of fixed solids (mg/l). |
| `DescargaLiquida` | `float` | Measured liquid discharge (m3/s). |
| `SolSedimentaveis` | `float` | Measured concentration of settleable solids (mg/l). |
| `SolTotais` | `float` | Measured concentration of total solids (mg/l). |
| `SolVolateis` | `float` | Measured concentration of volatile solids (mg/l). |
| `Sulfatos` | `float` | Measured concentration of sulfates (mg/l SO4). |
| `Sulfetos` | `float` | Measured concentration of sulfides (mg/l S). |
| `UranioTotal` | `float` | Measured concentration of total uranium (mg/l U). |
| `Vanadio` | `float` | Measured concentration of vanadium (mg/l V). |
| `Zinco` | `float` | Measured concentration of zinc (mg/l Zn). |
| `n11Dicloroeteno` | `float` | Measured concentration of 1,1-dichloroethene (mg/l). |
| `n12Dicloroetano` | `float` | Measured concentration of 1,2-dichloroethane (mg/l). |
| `DQO` | `float` | Measured chemical oxygen demand (mg/l O2). |

</details>

### QualAguaStatus (WaterQualityStatus)

*Model: `WaterQualityStatus` · Table: `QualAguaStatus`*

Status flags for each water-quality parameter.

| Field | Type | Description |
| :--- | :--- | :--- |
| `QualAguaID` | `int` | Foreign key to the water-quality measurement. |

#### Generated columns

| Field | Type | Description |
| :--- | :--- | :--- |
| `QualAgua001Status`..`QualAgua147Status` | `int` | Status flag for each water-quality parameter. |

### Granulometria (Granulometry)

*Model: `Granulometry` · Table: `Granulometria`*

Granulometric analyses of bed material, bed load, and suspended sediment.

#### Sampling metadata

| Field | Type | Description |
| :--- | :--- | :--- |
| `EstacaoCodigo` | `int` | Station code identifier of the record. |
| `NivelConsistencia` | `int` | Indicates the consistency of the record.<br>0 - Raw.<br>1 - Consisted. |
| `Data` | `datetime` | Date of measurements. |
| `HoraInicial` | `datetime` | Initial time of the granulometry sampling. |
| `HoraFinal` | `datetime` | Final time of the granulometry sampling. |
| `Cota` | `float` | Stage during sampling (cm). |
| `Largura` | `float` | River width during sampling (m). |
| `TipoAmostra` | `int` | ANA sample-type code. |
| `TipoColeta` | `str` | Sampling method (for example IIL, IID, Fundo or Integrada). |
| `TipoEquip` | `str` | Sampling equipment (for example D-49, DH-48 or Rock Island). |
| `ProfTotal` | `float` | Total sampling depth (m). |
| `OrdemColeta` | `int` | Order of the sample in the sampling campaign. |
| `DistPTOInicial` | `float` | Distance from the initial point to the sampling point (m). |
| `ChuvaUlt48` | `int` | ANA flag indicating whether it rained in the 48 hours before sampling. |

#### Bed material (`MatFundo*`)

| Field | Type | Description |
| :--- | :--- | :--- |
| `MatFundo15_9` | `float` | Percentage of bed material finer than 15.9 mm. |
| `MatFundo8_0` | `float` | Percentage of bed material finer than 8.0 mm. |
| `MatFundo4_0` | `float` | Percentage of bed material finer than 4.0 mm. |
| `MatFundo2_0` | `float` | Percentage of bed material finer than 2.0 mm. |
| `MatFundo1_0` | `float` | Percentage of bed material finer than 1.0 mm. |
| `MatFundo0_5` | `float` | Percentage of bed material finer than 0.5 mm. |
| `MatFundo0_25` | `float` | Percentage of bed material finer than 0.25 mm. |
| `MatFundo0_125` | `float` | Percentage of bed material finer than 0.125 mm. |
| `MatFundo0_0625` | `float` | Percentage of bed material finer than 0.0625 mm. |
| `MatFundoArgila` | `float` | Percentage of clay in the bed-material sample. |
| `MatFundoSilte` | `float` | Percentage of silt in the bed-material sample. |
| `MatFundoAreia` | `float` | Percentage of sand in the bed-material sample. |
| `MatFundoPedregulho` | `float` | Percentage of gravel in the bed-material sample. |
| `MatFundo0_0_a_0_0156` | `float` | Percentage of bed material in the 0.0-0.0156 mm grain-size range. |
| `MatFundo0_0157_a_0_02` | `float` | Percentage of bed material in the 0.0157-0.02 mm grain-size range. |
| `MatFundo0_0201_a_0_0625` | `float` | Percentage of bed material in the 0.0201-0.0625 mm grain-size range. |
| `MatFundo0_0626_a_0_1250` | `float` | Percentage of bed material in the 0.0626-0.1250 mm grain-size range. |
| `MatFundo0_1251_a_0_25` | `float` | Percentage of bed material in the 0.1251-0.25 mm grain-size range. |
| `MatFundo0_2501_a_0_5` | `float` | Percentage of bed material in the 0.2501-0.5 mm grain-size range. |
| `MatFundo0_501_a_1_0` | `float` | Percentage of bed material in the 0.501-1.0 mm grain-size range. |
| `MatFundo1_0001_a_2_0` | `float` | Percentage of bed material in the 1.0001-2.0 mm grain-size range. |
| `MatFundo2_0001_a_4_0` | `float` | Percentage of bed material in the 2.0001-4.0 mm grain-size range. |
| `MatFundo4_0001_a_8_0` | `float` | Percentage of bed material in the 4.0001-8.0 mm grain-size range. |
| `MatFundo8_0001_a_16_000` | `float` | Percentage of bed material in the 8.0001-16.000 mm grain-size range. |
| `MatFundoD10` | `float` | Bed material grain diameter at which 10% of the sample is finer (mm). |
| `MatFundoD16` | `float` | Bed material grain diameter at which 16% of the sample is finer (mm). |
| `MatFundoD35` | `float` | Bed material grain diameter at which 35% of the sample is finer (mm). |
| `MatFundoD50` | `float` | Bed material grain diameter at which 50% of the sample is finer (mm). |
| `MatFundoD65` | `float` | Bed material grain diameter at which 65% of the sample is finer (mm). |
| `MatFundoD84` | `float` | Bed material grain diameter at which 84% of the sample is finer (mm). |
| `MatFundoD90` | `float` | Bed material grain diameter at which 90% of the sample is finer (mm). |

#### Bed load (`MatArraste*`)

| Field | Type | Description |
| :--- | :--- | :--- |
| `MatArrasteVazao` | `float` | Flow rate during bed-load sampling (m3/s). |
| `MatArrasteLargRio` | `float` | River width at the bed-load sampling section (m). |
| `MatArrasteLargEquip` | `float` | Width of the bed-load sampler (m). |
| `MatArrastePesoMat` | `float` | Mass of bed-load material collected (g). |
| `MatArrasteVelMedia` | `float` | Mean water velocity during bed-load sampling (m/s). |
| `MatArrasteTempAgua` | `float` | Water temperature during bed-load sampling (C). |
| `MatArrasteTempAr` | `float` | Air temperature during bed-load sampling (C). |
| `MatArrasteTempoColeta` | `float` | Bed-load sampling duration (min). |
| `MatArrasteArraste` | `float` | Bed-load transport rate (t/day). |
| `MatArraste15_9` | `float` | Percentage of bed load finer than 15.9 mm. |
| `MatArraste8_0` | `float` | Percentage of bed load finer than 8.0 mm. |
| `MatArraste4_0` | `float` | Percentage of bed load finer than 4.0 mm. |
| `MatArraste2_0` | `float` | Percentage of bed load finer than 2.0 mm. |
| `MatArraste1_0` | `float` | Percentage of bed load finer than 1.0 mm. |
| `MatArraste0_5` | `float` | Percentage of bed load finer than 0.5 mm. |
| `MatArraste0_25` | `float` | Percentage of bed load finer than 0.25 mm. |
| `MatArraste0_125` | `float` | Percentage of bed load finer than 0.125 mm. |
| `MatArraste0_0625` | `float` | Percentage of bed load finer than 0.0625 mm. |
| `MatArrasteArgila` | `float` | Percentage of clay in the bed-load sample. |
| `MatArrasteSilte` | `float` | Percentage of silt in the bed-load sample. |
| `MatArrasteAreia` | `float` | Percentage of sand in the bed-load sample. |
| `MatArrastePedregulho` | `float` | Percentage of gravel in the bed-load sample. |
| `MatArraste0_0_a_0_0156` | `float` | Percentage of bed load in the 0.0-0.0156 mm grain-size range. |
| `MatArraste0_0157_a_0_02` | `float` | Percentage of bed load in the 0.0157-0.02 mm grain-size range. |
| `MatArraste0_0201_a_0_0625` | `float` | Percentage of bed load in the 0.0201-0.0625 mm grain-size range. |
| `MatArraste0_0626_a_0_1250` | `float` | Percentage of bed load in the 0.0626-0.1250 mm grain-size range. |
| `MatArraste0_1251_a_0_25` | `float` | Percentage of bed load in the 0.1251-0.25 mm grain-size range. |
| `MatArraste0_2501_a_0_5` | `float` | Percentage of bed load in the 0.2501-0.5 mm grain-size range. |
| `MatArraste0_501_a_1_0` | `float` | Percentage of bed load in the 0.501-1.0 mm grain-size range. |
| `MatArraste1_0001_a_2_0` | `float` | Percentage of bed load in the 1.0001-2.0 mm grain-size range. |
| `MatArraste2_0001_a_4_0` | `float` | Percentage of bed load in the 2.0001-4.0 mm grain-size range. |
| `MatArraste4_0001_a_8_0` | `float` | Percentage of bed load in the 4.0001-8.0 mm grain-size range. |
| `MatArraste8_0001_a_16_000` | `float` | Percentage of bed load in the 8.0001-16.000 mm grain-size range. |
| `MatArrasteD10` | `float` | Bed load grain diameter at which 10% of the sample is finer (mm). |
| `MatArrasteD16` | `float` | Bed load grain diameter at which 16% of the sample is finer (mm). |
| `MatArrasteD35` | `float` | Bed load grain diameter at which 35% of the sample is finer (mm). |
| `MatArrasteD50` | `float` | Bed load grain diameter at which 50% of the sample is finer (mm). |
| `MatArrasteD65` | `float` | Bed load grain diameter at which 65% of the sample is finer (mm). |
| `MatArrasteD84` | `float` | Bed load grain diameter at which 84% of the sample is finer (mm). |
| `MatArrasteD90` | `float` | Bed load grain diameter at which 90% of the sample is finer (mm). |

#### Suspended sediment (`MatSusp*`)

| Field | Type | Description |
| :--- | :--- | :--- |
| `MatSusp15_9` | `float` | Percentage of suspended sediment finer than 15.9 mm. |
| `MatSusp8_0` | `float` | Percentage of suspended sediment finer than 8.0 mm. |
| `MatSusp4_0` | `float` | Percentage of suspended sediment finer than 4.0 mm. |
| `MatSusp2_0` | `float` | Percentage of suspended sediment finer than 2.0 mm. |
| `MatSusp1_0` | `float` | Percentage of suspended sediment finer than 1.0 mm. |
| `MatSusp0_5` | `float` | Percentage of suspended sediment finer than 0.5 mm. |
| `MatSusp0_25` | `float` | Percentage of suspended sediment finer than 0.25 mm. |
| `MatSusp0_125` | `float` | Percentage of suspended sediment finer than 0.125 mm. |
| `MatSusp0_0625` | `float` | Percentage of suspended sediment finer than 0.0625 mm. |
| `MatSuspArgila` | `float` | Percentage of clay in the suspended-sediment sample. |
| `MatSuspSilte` | `float` | Percentage of silt in the suspended-sediment sample. |
| `MatSuspAreia` | `float` | Percentage of sand in the suspended-sediment sample. |
| `MatSuspPedregulho` | `float` | Percentage of gravel in the suspended-sediment sample. |
| `MatSusp0_0_a_0_0156` | `float` | Percentage of suspended sediment in the 0.0-0.0156 mm grain-size range. |
| `MatSusp0_0157_a_0_02` | `float` | Percentage of suspended sediment in the 0.0157-0.02 mm grain-size range. |
| `MatSusp0_0201_a_0_0625` | `float` | Percentage of suspended sediment in the 0.0201-0.0625 mm grain-size range. |
| `MatSusp0_0626_a_0_1250` | `float` | Percentage of suspended sediment in the 0.0626-0.1250 mm grain-size range. |
| `MatSusp0_1251_a_0_25` | `float` | Percentage of suspended sediment in the 0.1251-0.25 mm grain-size range. |
| `MatSusp0_2501_a_0_5` | `float` | Percentage of suspended sediment in the 0.2501-0.5 mm grain-size range. |
| `MatSusp0_501_a_1_0` | `float` | Percentage of suspended sediment in the 0.501-1.0 mm grain-size range. |
| `MatSusp1_0001_a_2_0` | `float` | Percentage of suspended sediment in the 1.0001-2.0 mm grain-size range. |
| `MatSusp2_0001_a_4_0` | `float` | Percentage of suspended sediment in the 2.0001-4.0 mm grain-size range. |
| `MatSusp4_0001_a_8_0` | `float` | Percentage of suspended sediment in the 4.0001-8.0 mm grain-size range. |
| `MatSusp8_0001_a_16_000` | `float` | Percentage of suspended sediment in the 8.0001-16.000 mm grain-size range. |
| `MatSuspD10` | `float` | Suspended sediment grain diameter at which 10% of the sample is finer (mm). |
| `MatSuspD16` | `float` | Suspended sediment grain diameter at which 16% of the sample is finer (mm). |
| `MatSuspD35` | `float` | Suspended sediment grain diameter at which 35% of the sample is finer (mm). |
| `MatSuspD50` | `float` | Suspended sediment grain diameter at which 50% of the sample is finer (mm). |
| `MatSuspD65` | `float` | Suspended sediment grain diameter at which 65% of the sample is finer (mm). |
| `MatSuspD84` | `float` | Suspended sediment grain diameter at which 84% of the sample is finer (mm). |
| `MatSuspD90` | `float` | Suspended sediment grain diameter at which 90% of the sample is finer (mm). |

### PerfilTransversal (CrossSection)

*Model: `CrossSection` · Table: `PerfilTransversal`*

Cross-section surveys.

| Field | Type | Description |
| :--- | :--- | :--- |
| `ANA_RegistroID` | `float` | ANA record identifier used as the external business key. |
| `EstacaoCodigo` | `int` | Station code identifier of the record. |
| `NivelConsistencia` | `int` | Indicates the consistency of the record.<br>0 - Raw.<br>1 - Consisted. |
| `Data` | `datetime` | Date of measurements. |
| `NumLevantamento` | `int` | Cross-section survey number. |
| `TipoSecao` | `int` | Cross-section type.<br>1 - Gauge.<br>2 - Measurement. |
| `NumVerticais` | `int` | Number of measured verticals. |
| `DistanciaPIPF` | `float` | Distance between the initial (PI) and final (PF) points of the profile (m); PI is on the left bank and PF on the right bank. |
| `EixoXDistMaxima` | `float` | Maximum X-axis distance of the cross-section (m). |
| `EixoXDistMinima` | `float` | Minimum X-axis distance of the cross-section (m). |
| `EixoYCotaMaxima` | `float` | Maximum Y-axis stage of the cross-section (cm). |
| `EixoYCotaMinima` | `float` | Minimum Y-axis stage of the cross-section (cm). |
| `ElmGeomPassoCota` | `float` | Stage step used for the geometric profile elements (cm). |
| `Observacoes` | `str` | Observations about the cross-section measurement. |

### PerfilTransversalVert (VerticalCrossSection)

*Model: `VerticalCrossSection` · Table: `PerfilTransversalVert`*

Vertical measurements within cross-section surveys.

| Field | Type | Description |
| :--- | :--- | :--- |
| `PerfilTransversalID` | `int` | Foreign key to PerfilTransversal.RegistroID. |
| `Cota` | `float` | Stage of the vertical (cm). |
| `Distancia` | `float` | Distance of the vertical from the initial point (m). |

---

*Generated from `hidrocli/models/hidro.py` by `hidro-docs`.*
