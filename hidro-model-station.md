# Estacao (Station)

[← Hidro Models](hidro-models)

*Model: `Station` · Table: `Estacao`*

Hydrometeorological stations, including location, operator, observation periods, and network types.

## Identification

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `Codigo` | `int` | `codigoestacao` | UQ | Unique identifier of the station. |
| `Nome` | `str` | `Estacao_Nome` | — | Name of the station. |
| `CodigoAdicional` | `str` | `Codigo_Adicional` | — | Original or additional identifier of the station. |
| `BaciaCodigo` | `int` | `codigobacia` | — | Identifier of the basin where is the station. |
| `SubBaciaCodigo` | `int` | `Sub_Bacia_Codigo` | FK | Identifier of the sub-basin where is the station. |
| `RioCodigo` | `int` | `Rio_Codigo` | FK | Identifier of the river where is the station. |
| `MunicipioCodigo` | `int` | `Municipio_Codigo` | FK | Identifier of the town which the station is located. |
| `EstadoSigla` | `str` | `UF_Estacao` | FK | Acronym of the state where the station is located. |

## Location

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `Latitude` | `float` | `Latitude` | — | Latitude of the station. |
| `Longitude` | `float` | `Longitude` | — | Longitude of the station. |
| `Altitude` | `float` | `Altitude` | — | Altitude of the station. |
| `AreaDrenagem` | `float` | `Area_Drenagem` | — | Drainage area of the station in km2. |

## Operation

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `OperadoraCodigo` | `int` | `Operadora_Codigo` | — | Identifier of the operator of the station. |
| `OperadoraUnidade` | `int` | `Codigo_Operadora_Unidade_UF` | — | Code of the operator unity of the station. |
| `OperadoraSubUnidade` | `int` | `Operadora_Sub_Unidade_UF` | — | Identifier of the operator sub-unity of the station. |
| `ResponsavelCodigo` | `int` | `Responsavel_Codigo` | — | Identifier of who owns jurisdiction over the station. |
| `ResponsavelUnidade` | `int` | `Responsavel_Unidade_UF` | — | Identifier of the unity which belongs the station. |
| `Operando` | `int` | `Operando` | — | Identifies if the station still operating. 0 - No. 1 - Yes. |
| `UltimaAtualizacao` | `datetime` | `Data_Ultima_Atualizacao` | — | Date of last alteration of station data. |

## Observation periods

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `PeriodoDescLiquidaFim` | `datetime` | `Data_Periodo_Desc_Liquida_Fim` | — | Final date of observation of discharge flow on the station. |
| `PeriodoDescLiquidaInicio` | `datetime` | `Data_Periodo_Desc_liquida_Inicio` | — | Start date of observation of discharge flow on the station. |
| `PeriodoClimatologicaFim` | `datetime` | `Data_Periodo_Climatologica_Fim` | — | Final date of observation of climatology on the station. |
| `PeriodoClimatologicaInicio` | `datetime` | `Data_Periodo_Climatologica_Inicio` | — | Start date of observation of climatology on the station. |
| `PeriodoEscalaFim` | `datetime` | `Data_Periodo_Escala_Fim` | — | Final date of observation of scale on the station. |
| `PeriodoEscalaInicio` | `datetime` | `Data_Periodo_Escala_Inicio` | — | Start date of observation of scale the station. |
| `PeriodoPiezometriaFim` | `datetime` | `Data_Periodo_Piezometria_Fim` | — | Final date of observation of piezometry on the station. |
| `PeriodoPiezometriaInicio` | `datetime` | `Data_Periodo_Piezometria_Inicio` | — | Start date of observation of piezometry on the station. |
| `PeriodoPluviometroFim` | `datetime` | `Data_Periodo_Pluviometro_Fim` | — | Final date of observation of pluviometry on the station. |
| `PeriodoPluviometroInicio` | `datetime` | `Data_Periodo_Pluviometro_Inicio` | — | Start date of observation of pluviometry on the station. |
| `PeriodoQualAguaFim` | `datetime` | `Data_Periodo_Qual_Agua_Fim` | — | Final date of observation of water quality on the station. |
| `PeriodoQualAguaInicio` | `datetime` | `Data_Periodo_Qual_Agua_Inicio` | — | Start date of observation of water quality on the station. |
| `PeriodoRegistradorChuvaFim` | `datetime` | `Data_Periodo_Registrador_Chuva_Fim` | — | Final date of observation of rain on the station. |
| `PeriodoRegistradorChuvaInicio` | `datetime` | `Data_Periodo_Registrador_Chuva_Inicio` | — | Start date of observation of rain on the station. |
| `PeriodoRegistradorNivelFim` | `datetime` | `Data_Periodo_Registrador_Nivel_Fim` | — | Final date of observation of level registry on the station. |
| `PeriodoRegistradorNivelInicio` | `datetime` | `Data_Periodo_Registrador_Nivel_Inicio` | — | Start date of observation of level registry on the station. |
| `PeriodoSedimentosFim` | `datetime` | `Data_Periodo_Sedimento_Fim` | — | Final date of observation of sediments on the station. |
| `PeriodoSedimentosInicio` | `datetime` | `Data_Periodo_Sedimento_Inicio` | — | Start date of observation of sediments on the station. |
| `PeriodoTanqueEvapoFim` | `datetime` | `Data_Periodo_Tanque_Evapo_Fim` | — | Final date of observation of tank evaporation on the station. |
| `PeriodoTanqueEvapoInicio` | `datetime` | `Data_Periodo_Tanque_Evapo_Inicio` | — | Start date of observation of tank evaporation on the station. |
| `PeriodoTelemetricaFim` | `datetime` | `Data_Periodo_Telemetrica_Fim` | — | Final date of observation of telemetry on the station. |
| `PeriodoTelemetricaInicio` | `datetime` | `Data_Periodo_Telemetrica_Inicio` | — | Start date of observation of telemetry on the station. |

## Station types

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `TipoEstacaoClimatologica` | `int` | `Tipo_Estacao_Climatologica` | — | Identifies if the station makes climatological measurements. 0 - No. 1 - Yes. |
| `TipoEstacaoDescLiquida` | `int` | `Tipo_Estacao_Desc_Liquida` | — | Identifies if the station makes discharge flow measurements. 0 - No. 1 - Yes. |
| `TipoEstacao` | `int` | — | — | Type of the station. 1 - Fluviometric. 2 - Pluviometric. |
| `TipoEstacaoEscala` | `int` | `Tipo_Estacao_Escala` | — | Identifies if the station measures stage with scale. 0 - No. 1 - Yes. |
| `TipoEstacaoPiezometria` | `int` | `Tipo_Estacao_Piezometria` | — | Identifies if the station makes piezometric measurements. 0 - No. 1 - Yes. |
| `TipoEstacaoPluviometro` | `int` | `Tipo_Estacao_Pluviometro` | — | Identifies if the station makes pluviometric measurements. 0 - No. 1 - Yes. |
| `TipoEstacaoQualAgua` | `int` | `Tipo_Estacao_Qual_Agua` | — | Identifies if the station makes water quality measurements. 0 - No. 1 - Yes. |
| `TipoEstacaoRegistradorChuva` | `int` | `Tipo_Estacao_Registrador_Chuva` | — | Identifies if the station measures rainfall with a rain recorder. 0 - No. 1 - Yes. |
| `TipoEstacaoRegistradorNivel` | `int` | `Tipo_Estacao_Registrador_Nivel` | — | Identifies if the station measures stage with a level recorder. 0 - No. 1 - Yes. |
| `TipoEstacaoSedimentos` | `int` | `Tipo_Estacao_Sedimentos` | — | Identifies if the station makes sediments measurements. 0 - No. 1 - Yes. |
| `TipoEstacaoTanqueEvapo` | `int` | `Tipo_Estacao_Tanque_evapo` | — | Identifies if the station makes tank evaporation measurements. 0 - No. 1 - Yes. |
| `TipoEstacaoTelemetrica` | `int` | `Tipo_Estacao_Telemetrica` | — | Identifies if the station makes telemetric measurements. 0 - No. 1 - Yes. |

## Network types

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `TipoRedeBasica` | `int` | `Tipo_Rede_Basica` | — | Identifies if the station is basic type. 0 - No. 1 - Yes. |
| `TipoRedeCaptacao` | `int` | `Tipo_Rede_Captacao` | — | Identifies if the station has captation.<br><strong>0</strong> &mdash; No.<br><strong>1</strong> &mdash; Domestic use.<br><strong>2</strong> &mdash; Industrial use.<br><strong>3</strong> &mdash; Irrigation use.<br><strong>4</strong> &mdash; Recreational use.<br><strong>5</strong> &mdash; Fish farming.<br><strong>6</strong> &mdash; Generation.<br><strong>7</strong> &mdash; General. |
| `TipoRedeClasseVazao` | `int` | `Tipo_Rede_Classe_Vazao` | — | <strong>0</strong> &mdash; No.<br><strong>1</strong> &mdash; Observated flow rate.<br><strong>2</strong> &mdash; Natural flow rate.<br><strong>3</strong> &mdash; Equivalent flow rate.<br><strong>4</strong> &mdash; Turbinated flow rate.<br><strong>5</strong> &mdash; Poured flow rate.<br><strong>6</strong> &mdash; Afluent flow rate.<br><strong>7</strong> &mdash; Bottom flow rate. |
| `TipoRedeCursoDagua` | `int` | `Tipo_Rede_Curso_Dagua` | — | <strong>0</strong> &mdash; No.<br><strong>1</strong> &mdash; Water source.<br><strong>2</strong> &mdash; Main course.<br><strong>3</strong> &mdash; Afluent.<br><strong>4</strong> &mdash; Sub-afluent.<br><strong>5</strong> &mdash; Other afluent.<br><strong>6</strong> &mdash; Storm drain.<br><strong>7</strong> &mdash; Domestic sewer.<br><strong>8</strong> &mdash; Industrial sewer.<br><strong>9</strong> &mdash; Other. |
| `TipoRedeEnergetica` | `int` | `Tipo_Rede_Energetica` | — | Identifies if the station is energy-related type. 0 - No. 1 - Yes. |
| `TipoRedeEstrategica` | `int` | `Tipo_Rede_Estrategica` | — | Identifies if the station is strategical type. 0 - No. 1 - Yes. |
| `TipoRedeNavegacao` | `int` | `Tipo_Rede_Navegacao` | — | Identifies if the station is navigational type. 0 - No. 1 - Yes. |
| `TipoRedeQualAgua` | `int` | `Tipo_Rede_Qual_Agua` | — | <strong>0</strong> &mdash; No.<br><strong>1</strong> &mdash; Special.<br><strong>2</strong> &mdash; Freshwater class 1<br><strong>3</strong> &mdash; Freshwater class 2<br><strong>4</strong> &mdash; Freshwater class 3<br><strong>5</strong> &mdash; Freshwater class 4<br><strong>6</strong> &mdash; Salt water (1)<br><strong>7</strong> &mdash; Salt water (2)<br><strong>8</strong> &mdash; Brackish water (1)<br><strong>9</strong> &mdash; Brackish water (2)<br><strong>10</strong> &mdash; No classification. |
| `TipoRedeSedimentos` | `int` | `Tipo_Rede_Sedimentos` | — | Identifies if the station is sediment type. 0 - No. 1 - Yes. |

## Related

[Chuvas](hidro-model-rain) · [Cotas](hidro-model-stage) · [CurvaDescarga](hidro-model-ratingcurve) · [Granulometria](hidro-model-granulometry) · [PerfilTransversal](hidro-model-crosssection) · [QualAgua](hidro-model-waterquality) · [ResumoDescarga](hidro-model-dischargemeasurement) · [Sedimentos](hidro-model-sediments) · [Telemetria](hidro-model-telemetry) · [Vazoes](hidro-model-flowrate) · [Estado](hidro-model-state) · [Municipio](hidro-model-township) · [Rio](hidro-model-river) · [SubBacia](hidro-model-subbasin)


[← Hidro Models](hidro-models)
