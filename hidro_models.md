# hidro_models module

### *class* hidro_models.Basin(\*\*kwargs)

Bases: [`HidroBaseModel`](#hidro_models.HidroBaseModel)

#### Codigo

#### DataAlt

#### DataIns

#### Importado

#### ImportadoRepetido

#### Nome

#### RegistroID

#### Removido

#### Temporario

#### *classmethod* from_json(json_data: dict)

### *class* hidro_models.CrossSection(\*\*kwargs)

Bases: [`HidroBaseModel`](#hidro_models.HidroBaseModel)

#### Data

#### DataAlt

#### DataIns

#### DistanciaPIPF

#### EixoXDistMaxima

#### EixoXDistMinima

#### EixoYCotaMaxima

#### EixoYCotaMinima

#### ElmGeomPassoCota

#### EstacaoCodigo

#### Importado

#### ImportadoRepetido

#### NivelConsistencia

#### NumLevantamento

#### NumVerticais

#### Observacoes

#### RegistroID

#### Removido

#### Temporario

#### TipoSecao

#### *classmethod* from_json(json_data: dict)

### *class* hidro_models.DischargeFlow(\*\*kwargs)

Bases: [`HidroBaseModel`](#hidro_models.HidroBaseModel)

#### CoefA

#### CoefA0

#### CoefA1

#### CoefA2

#### CoefA3

#### CoefH0

#### CoefN

#### CotaMaxima

#### CotaMinima

#### DataAlt

#### DataIns

#### EstacaoCodigo

#### Importado

#### ImportadoRepetido

#### NivelConsistencia

#### NumeroCurva

#### PeriodoValidadeFim

#### PeriodoValidadeInicio

#### RegistroID

#### Removido

#### TabelaPassoCota

#### Temporario

#### TipoCurva

#### TipoEquacao

#### *classmethod* from_json(json_data: dict)

### *class* hidro_models.DischargeSummary(\*\*kwargs)

Bases: [`HidroBaseModel`](#hidro_models.HidroBaseModel)

#### AreaMolhada

#### Cota

#### Data

#### DataAlt

#### DataIns

#### EstacaoCodigo

#### Importado

#### ImportadoRepetido

#### Largura

#### NivelConsistencia

#### Profundidade

#### RegistroID

#### Removido

#### Temporario

#### Vazao

#### VelMedia

#### *classmethod* from_json(json_data: dict)

### *class* hidro_models.Entity(\*\*kwargs)

Bases: [`HidroBaseModel`](#hidro_models.HidroBaseModel)

#### Codigo

#### DataAlt

#### DataIns

#### Importado

#### ImportadoRepetido

#### Nome

#### RegistroID

#### Removido

#### Sigla

#### Temporario

#### *classmethod* from_json(json_data: dict)

### *class* hidro_models.FlowRate(\*\*kwargs)

Bases: [`HidroBaseModel`](#hidro_models.HidroBaseModel)

#### Data

#### DataAlt

#### DataIns

#### DiaMaxima

#### DiaMinima

#### EstacaoCodigo

#### Importado

#### ImportadoRepetido

#### Maxima

#### MaximaStatus

#### Media

#### MediaAnual

#### MediaAnualStatus

#### MediaDiaria

#### MediaStatus

#### MetodoObtencaoVazoes

#### Minima

#### MinimaStatus

#### NivelConsistencia

#### RegistroID

#### Removido

#### Temporario

#### Vazao01

#### Vazao01Status

#### Vazao02

#### Vazao02Status

#### Vazao03

#### Vazao03Status

#### Vazao04

#### Vazao04Status

#### Vazao05

#### Vazao05Status

#### Vazao06

#### Vazao06Status

#### Vazao07

#### Vazao07Status

#### Vazao08

#### Vazao08Status

#### Vazao09

#### Vazao09Status

#### Vazao10

#### Vazao10Status

#### Vazao11

#### Vazao11Status

#### Vazao12

#### Vazao12Status

#### Vazao13

#### Vazao13Status

#### Vazao14

#### Vazao14Status

#### Vazao15

#### Vazao15Status

#### Vazao16

#### Vazao16Status

#### Vazao17

#### Vazao17Status

#### Vazao18

#### Vazao18Status

#### Vazao19

#### Vazao19Status

#### Vazao20

#### Vazao20Status

#### Vazao21

#### Vazao21Status

#### Vazao22

#### Vazao22Status

#### Vazao23

#### Vazao23Status

#### Vazao24

#### Vazao24Status

#### Vazao25

#### Vazao25Status

#### Vazao26

#### Vazao26Status

#### Vazao27

#### Vazao27Status

#### Vazao28

#### Vazao28Status

#### Vazao29

#### Vazao29Status

#### Vazao30

#### Vazao30Status

#### Vazao31

#### Vazao31Status

#### *classmethod* from_json(json_data: dict)

#### i *= 31*

### *class* hidro_models.Granulometry(\*\*kwargs)

Bases: [`HidroBaseModel`](#hidro_models.HidroBaseModel)

#### ChuvaUlt48

#### Cota

#### DataAlt

#### DataIns

#### DistPTOInicial

#### EstacaoCodigo

#### Importado

#### ImportadoRepetido

#### Largura

#### MatArraste0_0157_a_0_02

#### MatArraste0_0201_a_0_0625

#### MatArraste0_0625

#### MatArraste0_0626_a_0_1250

#### MatArraste0_0_a_0_0156

#### MatArraste0_125

#### MatArraste0_1251_a_0_25

#### MatArraste0_25

#### MatArraste0_2501_a_0_5

#### MatArraste0_5

#### MatArraste0_501_a_1_0

#### MatArraste15_9

#### MatArraste1_0

#### MatArraste1_0001_a_2_0

#### MatArraste2_0

#### MatArraste2_0001_a_4_0

#### MatArraste4_0

#### MatArraste4_0001_a_8_0

#### MatArraste8_0

#### MatArraste8_0001_a_16_000

#### MatArrasteAreia

#### MatArrasteArgila

#### MatArrasteArraste

#### MatArrasteD10

#### MatArrasteD16

#### MatArrasteD35

#### MatArrasteD50

#### MatArrasteD65

#### MatArrasteD84

#### MatArrasteD90

#### MatArrasteLargEquip

#### MatArrasteLargRio

#### MatArrastePedregulho

#### MatArrastePesoMat

#### MatArrasteSilte

#### MatArrasteTempAgua

#### MatArrasteTempAr

#### MatArrasteTempoColeta

#### MatArrasteVazao

#### MatArrasteVelMedia

#### MatFundo0_0157_a_0_02

#### MatFundo0_0201_a_0_0625

#### MatFundo0_0625

#### MatFundo0_0626_a_0_1250

#### MatFundo0_0_a_0_0156

#### MatFundo0_125

#### MatFundo0_1251_a_0_25

#### MatFundo0_25

#### MatFundo0_2501_a_0_5

#### MatFundo0_5

#### MatFundo0_501_a_1_0

#### MatFundo15_9

#### MatFundo1_0

#### MatFundo1_0001_a_2_0

#### MatFundo2_0

#### MatFundo2_0001_a_4_0

#### MatFundo4_0

#### MatFundo4_0001_a_8_0

#### MatFundo8_0

#### MatFundo8_0001_a_16_000

#### MatFundoAreia

#### MatFundoArgila

#### MatFundoD10

#### MatFundoD16

#### MatFundoD35

#### MatFundoD50

#### MatFundoD65

#### MatFundoD84

#### MatFundoD90

#### MatFundoPedregulho

#### MatFundoSilte

#### MatSusp0_0157_a_0_02

#### MatSusp0_0201_a_0_0625

#### MatSusp0_0625

#### MatSusp0_0626_a_0_1250

#### MatSusp0_0_a_0_0156

#### MatSusp0_125

#### MatSusp0_1251_a_0_25

#### MatSusp0_25

#### MatSusp0_2501_a_0_5

#### MatSusp0_5

#### MatSusp0_501_a_1_0

#### MatSusp15_9

#### MatSusp1_0

#### MatSusp1_0001_a_2_0

#### MatSusp2_0

#### MatSusp2_0001_a_4_0

#### MatSusp4_0

#### MatSusp4_0001_a_8_0

#### MatSusp8_0

#### MatSusp8_0001_a_16_000

#### MatSuspAreia

#### MatSuspArgila

#### MatSuspD10

#### MatSuspD16

#### MatSuspD35

#### MatSuspD50

#### MatSuspD65

#### MatSuspD84

#### MatSuspD90

#### MatSuspPedregulho

#### MatSuspSilte

#### NivelConsistencia

#### OrdemColeta

#### ProfTotal

#### RegistroID

#### Removido

#### Temporario

#### TipoAmostra

#### TipoColeta

#### TipoEquip

#### *classmethod* from_json(json_data: dict)

### *class* hidro_models.HidroBaseModel(\*\*kwargs)

Bases: `Base`

#### DataAlt *= Column(None, DateTime(), table=None)*

#### DataIns *= Column(None, DateTime(), table=None, default=ColumnElementColumnDefault(<sqlalchemy.sql.functions.now at 0x1ab1843f3e90; now>))*

#### Importado *= Column(None, SmallInteger(), table=None, default=ScalarElementColumnDefault(0))*

#### ImportadoRepetido *= Column(None, SmallInteger(), table=None, default=ScalarElementColumnDefault(0))*

#### RegistroID *= Column(None, Float(), table=None, primary_key=True, nullable=False)*

#### Removido *= Column(None, SmallInteger(), table=None, default=ScalarElementColumnDefault(0))*

#### Temporario *= Column(None, SmallInteger(), table=None, default=ScalarElementColumnDefault(0))*

### *class* hidro_models.Rain(\*\*kwargs)

Bases: [`HidroBaseModel`](#hidro_models.HidroBaseModel)

#### Chuva01

#### Chuva01Status

#### Chuva02

#### Chuva02Status

#### Chuva03

#### Chuva03Status

#### Chuva04

#### Chuva04Status

#### Chuva05

#### Chuva05Status

#### Chuva06

#### Chuva06Status

#### Chuva07

#### Chuva07Status

#### Chuva08

#### Chuva08Status

#### Chuva09

#### Chuva09Status

#### Chuva10

#### Chuva10Status

#### Chuva11

#### Chuva11Status

#### Chuva12

#### Chuva12Status

#### Chuva13

#### Chuva13Status

#### Chuva14

#### Chuva14Status

#### Chuva15

#### Chuva15Status

#### Chuva16

#### Chuva16Status

#### Chuva17

#### Chuva17Status

#### Chuva18

#### Chuva18Status

#### Chuva19

#### Chuva19Status

#### Chuva20

#### Chuva20Status

#### Chuva21

#### Chuva21Status

#### Chuva22

#### Chuva22Status

#### Chuva23

#### Chuva23Status

#### Chuva24

#### Chuva24Status

#### Chuva25

#### Chuva25Status

#### Chuva26

#### Chuva26Status

#### Chuva27

#### Chuva27Status

#### Chuva28

#### Chuva28Status

#### Chuva29

#### Chuva29Status

#### Chuva30

#### Chuva30Status

#### Chuva31

#### Chuva31Status

#### Data

#### DataAlt

#### DataIns

#### DiaMaxima

#### EstacaoCodigo

#### Importado

#### ImportadoRepetido

#### Maxima

#### MaximaStatus

#### NivelConsistencia

#### NumDiasDeChuva

#### NumDiasDeChuvaStatus

#### RegistroID

#### Removido

#### Temporario

#### TipoMedicaoChuvas

#### Total

#### TotalAnual

#### TotalAnualStatus

#### TotalStatus

#### *classmethod* from_json(json_data: dict)

#### i *= 31*

### *class* hidro_models.River(\*\*kwargs)

Bases: [`HidroBaseModel`](#hidro_models.HidroBaseModel)

#### BaciaCodigo

#### Codigo

#### DataAlt

#### DataIns

#### Importado

#### ImportadoRepetido

#### Jurisdicao

#### Nome

#### RegistroID

#### Removido

#### SubBaciaCodigo

#### Temporario

#### *classmethod* from_json(json_data: dict)

### *class* hidro_models.Sediments(\*\*kwargs)

Bases: [`HidroBaseModel`](#hidro_models.HidroBaseModel)

#### AreaMolhada

#### ConcentracaoDaAmostraExtra

#### ConcentracaoMatSuspensao

#### CondutividadeEletrica

#### Cota

#### CotaDeMedicao

#### Data

#### DataAlt

#### DataIns

#### DataLiq

#### EstacaoCodigo

#### Importado

#### ImportadoRepetido

#### Largura

#### NivelConsistencia

#### NumMedicao

#### NumMedicaoLiq

#### Observacoes

#### RegistroID

#### Removido

#### TemperaturaDaAgua

#### Temporario

#### Vazao

#### Velmedia

#### *classmethod* from_json(json_data: dict)

### *class* hidro_models.Stage(\*\*kwargs)

Bases: [`HidroBaseModel`](#hidro_models.HidroBaseModel)

#### Cota01

#### Cota01Status

#### Cota02

#### Cota02Status

#### Cota03

#### Cota03Status

#### Cota04

#### Cota04Status

#### Cota05

#### Cota05Status

#### Cota06

#### Cota06Status

#### Cota07

#### Cota07Status

#### Cota08

#### Cota08Status

#### Cota09

#### Cota09Status

#### Cota10

#### Cota10Status

#### Cota11

#### Cota11Status

#### Cota12

#### Cota12Status

#### Cota13

#### Cota13Status

#### Cota14

#### Cota14Status

#### Cota15

#### Cota15Status

#### Cota16

#### Cota16Status

#### Cota17

#### Cota17Status

#### Cota18

#### Cota18Status

#### Cota19

#### Cota19Status

#### Cota20

#### Cota20Status

#### Cota21

#### Cota21Status

#### Cota22

#### Cota22Status

#### Cota23

#### Cota23Status

#### Cota24

#### Cota24Status

#### Cota25

#### Cota25Status

#### Cota26

#### Cota26Status

#### Cota27

#### Cota27Status

#### Cota28

#### Cota28Status

#### Cota29

#### Cota29Status

#### Cota30

#### Cota30Status

#### Cota31

#### Cota31Status

#### Data

#### DataAlt

#### DataIns

#### DiaMaxima

#### DiaMinima

#### EstacaoCodigo

#### Importado

#### ImportadoRepetido

#### Maxima

#### MaximaStatus

#### Media

#### MediaAnual

#### MediaAnualStatus

#### MediaDiaria

#### MediaStatus

#### Minima

#### MinimaStatus

#### NivelConsistencia

#### RegistroID

#### Removido

#### Temporario

#### TipoMedicaoCotas

#### *classmethod* from_json(json_data: dict)

#### i *= 31*

### *class* hidro_models.State(\*\*kwargs)

Bases: [`HidroBaseModel`](#hidro_models.HidroBaseModel)

#### Codigo

#### CodigoIBGE

#### DataAlt

#### DataIns

#### Importado

#### ImportadoRepetido

#### Nome

#### RegistroID

#### Removido

#### Sigla

#### Temporario

#### *classmethod* from_json(json_data: dict)

### *class* hidro_models.Station(\*\*kwargs)

Bases: [`HidroBaseModel`](#hidro_models.HidroBaseModel)

#### Altitude

#### AreaDrenagem

#### BaciaCodigo

#### Codigo

#### CodigoAdicional

#### DataAlt

#### DataIns

#### EstadoCodigo

#### Importado

#### ImportadoRepetido

#### Latitude

#### Longitude

#### MunicipioCodigo

#### Nome

#### OperadoraCodigo

#### OperadoraSubUnidade

#### OperadoraUnidade

#### Operando

#### PeriodoClimatologicaFim

#### PeriodoClimatologicaInicio

#### PeriodoDescLiquidaFim

#### PeriodoDescLiquidaInicio

#### PeriodoEscalaFim

#### PeriodoEscalaInicio

#### PeriodoPiezometriaFim

#### PeriodoPiezometriaInicio

#### PeriodoPluviometroFim

#### PeriodoPluviometroInicio

#### PeriodoQualAguaFim

#### PeriodoQualAguaInicio

#### PeriodoRegistradorChuvaFim

#### PeriodoRegistradorChuvaInicio

#### PeriodoRegistradorNivelFim

#### PeriodoRegistradorNivelInicio

#### PeriodoSedimentosFim

#### PeriodoSedimentosInicio

#### PeriodoTanqueEvapoFim

#### PeriodoTanqueEvapoInicio

#### PeriodoTelemetricaFim

#### PeriodoTelemetricaInicio

#### RegistroID

#### Removido

#### ResponsavelCodigo

#### ResponsavelUnidade

#### RioCodigo

#### SubBaciaCodigo

#### Temporario

#### TipoEstacaoClimatologica

#### TipoEstacaoDescLiquida

#### TipoEstacaoEscala

#### TipoEstacaoPiezometria

#### TipoEstacaoPluviometro

#### TipoEstacaoQualAgua

#### TipoEstacaoRegistradorChuva

#### TipoEstacaoRegistradorNivel

#### TipoEstacaoSedimentos

#### TipoEstacaoTanqueEvapo

#### TipoEstacaoTelemetrica

#### TipoRedeBasica

#### TipoRedeCaptacao

#### TipoRedeClasseVazao

#### TipoRedeCursoDagua

#### TipoRedeEnergetica

#### TipoRedeEstrategica

#### TipoRedeNavegacao

#### TipoRedeQualAgua

#### TipoRedeSedimentos

#### UltimaAtualizacao

#### *classmethod* from_json(json_data: dict)

### *class* hidro_models.SubBasin(\*\*kwargs)

Bases: [`HidroBaseModel`](#hidro_models.HidroBaseModel)

#### BaciaCodigo

#### Codigo

#### DataAlt

#### DataIns

#### Importado

#### ImportadoRepetido

#### Nome

#### RegistroID

#### Removido

#### Temporario

#### *classmethod* from_json(json_data: dict)

### *class* hidro_models.Township(\*\*kwargs)

Bases: [`HidroBaseModel`](#hidro_models.HidroBaseModel)

#### Codigo

#### CodigoIBGE

#### DataAlt

#### DataIns

#### Importado

#### ImportadoRepetido

#### Nome

#### RegistroID

#### Removido

#### Temporario

#### *classmethod* from_json(json_data: dict)

### *class* hidro_models.VerticalCrossSection(\*\*kwargs)

Bases: `Base`

#### Cota

#### Distancia

#### RegistroID

#### Removido

#### *classmethod* from_json(json_data: dict, reg_id)

### *class* hidro_models.WaterQuality(\*\*kwargs)

Bases: [`HidroBaseModel`](#hidro_models.HidroBaseModel)

#### Acidez

#### Acido24Diclorofenoxiacetico

#### AlcalinidadeCO3

#### AlcalinidadeHCO3

#### AlcalinidadeOH

#### AlcalinidadeTotal

#### Aldrin

#### Algas

#### Aluminio

#### Aluminiodissolvido

#### AmoniaNaoIonizavel

#### Amoniaco

#### Arsenio

#### AzinfosEtil

#### BHC

#### BacteriasHeterotroficas

#### Bario

#### Benzeno

#### BenzoAPireno

#### Berilio

#### BifenilasPolicloradas

#### BismutoTotal

#### Boro

#### Borodissolvido

#### Cadmio

#### CalcioTotal

#### Carbaril

#### CarbonoOrganicoTotal

#### Choveu

#### Chumbo

#### Cianetolivre

#### Cianetos

#### Clordano

#### Cloretos

#### CloroResidual

#### Cobalto

#### Cobre

#### Cobredissolvido

#### Colifagos

#### ColiformesFecais

#### ColiformesTermotolerantes

#### ColiformesTotais

#### CompostosOrganoclorados

#### CompostosOrganofosforados

#### CondutividadeEletrica

#### CondutividadeEspecifica

#### ContagemBacteriasPlaca

#### Cor

#### CromoHexavalente

#### CromoTotal

#### CromoTrivalente

#### DBO

#### DDEPP

#### DDT

#### DQO

#### Data

#### DataAlt

#### DataIns

#### Demeton

#### Densidadecianobacterias

#### DescargaLiquida

#### Detergentes

#### Diazinon

#### Dieldrin

#### DodecacloroNonacloro

#### Dureza

#### DurezaTotal

#### Durezamagnesio

#### DySystonDisulfton

#### Endossulfan

#### Endrin

#### EnteroBacteriasPatogenicas

#### EpoxidoHeptacloro

#### Escherichia

#### EstacaoCodigo

#### EstreptococosFecais

#### Ethion

#### FerroDissolvido

#### FerroTotal

#### FitoplanctonQuantitativo

#### Fluoretos

#### FosfatoTotal

#### FosforoTotal

#### Fungos

#### Gution

#### Heptacloro

#### Hidrocarbonetos

#### IQA

#### Importado

#### ImportadoRepetido

#### IndiceFenois

#### Lindano

#### Litio

#### MagnesioTotal

#### Malation

#### Manganes

#### Mercurio

#### MetilParation

#### Metoxicloro

#### Niquel

#### Nitratos

#### Nitritos

#### NitrogenioAlbuminoide

#### NitrogenioAmoniacal

#### NitrogenioOrganico

#### NitrogenioTotal

#### NitrogenioTotalKJELDAHL

#### NivelConsistencia

#### NumMedicao

#### OD

#### ODsaturacao

#### OleosGraxas

#### OrtofosfatoTotal

#### ParametroProfundidade

#### Paration

#### Pentaclorofenol

#### Phosdrin

#### PosHorizColeta

#### PosVertColeta

#### PotassioTotal

#### Prata

#### Profundidade

#### Protozoarios

#### RegistroID

#### Removido

#### Salmonelas

#### Selenio

#### SilicaDissolvida

#### SodioTotal

#### SolDissolvidosFixos

#### SolDissolvidosTotais

#### SolDissolvidosVolateis

#### SolFixos

#### SolSedimentaveis

#### SolSuspensaoFixos

#### SolSuspensaoTotais

#### SolSuspensaoVolateis

#### SolTotais

#### SolVolateis

#### Sulfatos

#### Sulfetos

#### TempAmostra

#### TempAr

#### Temporario

#### TetracloretoCarbono

#### Tetracloroeteno

#### Toxafeno

#### Transparencia

#### Tricloroeteno

#### Turbidez

#### UranioTotal

#### Vanadio

#### Zinco

#### ZooplanctonTotal

#### *classmethod* from_json(json_data: dict)

#### n11Dicloroeteno

#### n12Dicloroetano

#### n245T

#### n245TP

#### n246Triclorofenol

#### pH

### *class* hidro_models.WaterQualityStatus(\*\*kwargs)

Bases: `Base`

#### QualAgua001Status

#### QualAgua002Status

#### QualAgua003Status

#### QualAgua004Status

#### QualAgua005Status

#### QualAgua006Status

#### QualAgua007Status

#### QualAgua008Status

#### QualAgua009Status

#### QualAgua010Status

#### QualAgua011Status

#### QualAgua012Status

#### QualAgua013Status

#### QualAgua014Status

#### QualAgua015Status

#### QualAgua016Status

#### QualAgua017Status

#### QualAgua018Status

#### QualAgua019Status

#### QualAgua020Status

#### QualAgua021Status

#### QualAgua022Status

#### QualAgua023Status

#### QualAgua024Status

#### QualAgua025Status

#### QualAgua026Status

#### QualAgua027Status

#### QualAgua028Status

#### QualAgua029Status

#### QualAgua030Status

#### QualAgua031Status

#### QualAgua032Status

#### QualAgua033Status

#### QualAgua034Status

#### QualAgua035Status

#### QualAgua036Status

#### QualAgua037Status

#### QualAgua038Status

#### QualAgua039Status

#### QualAgua040Status

#### QualAgua041Status

#### QualAgua042Status

#### QualAgua043Status

#### QualAgua044Status

#### QualAgua045Status

#### QualAgua046Status

#### QualAgua047Status

#### QualAgua048Status

#### QualAgua049Status

#### QualAgua050Status

#### QualAgua051Status

#### QualAgua052Status

#### QualAgua053Status

#### QualAgua054Status

#### QualAgua055Status

#### QualAgua056Status

#### QualAgua057Status

#### QualAgua058Status

#### QualAgua059Status

#### QualAgua060Status

#### QualAgua061Status

#### QualAgua062Status

#### QualAgua063Status

#### QualAgua064Status

#### QualAgua065Status

#### QualAgua066Status

#### QualAgua067Status

#### QualAgua068Status

#### QualAgua069Status

#### QualAgua070Status

#### QualAgua071Status

#### QualAgua072Status

#### QualAgua073Status

#### QualAgua074Status

#### QualAgua075Status

#### QualAgua076Status

#### QualAgua077Status

#### QualAgua078Status

#### QualAgua079Status

#### QualAgua080Status

#### QualAgua081Status

#### QualAgua082Status

#### QualAgua083Status

#### QualAgua084Status

#### QualAgua085Status

#### QualAgua086Status

#### QualAgua087Status

#### QualAgua088Status

#### QualAgua089Status

#### QualAgua090Status

#### QualAgua091Status

#### QualAgua092Status

#### QualAgua093Status

#### QualAgua094Status

#### QualAgua095Status

#### QualAgua096Status

#### QualAgua097Status

#### QualAgua098Status

#### QualAgua099Status

#### QualAgua100Status

#### QualAgua101Status

#### QualAgua102Status

#### QualAgua103Status

#### QualAgua104Status

#### QualAgua105Status

#### QualAgua106Status

#### QualAgua107Status

#### QualAgua108Status

#### QualAgua109Status

#### QualAgua110Status

#### QualAgua111Status

#### QualAgua112Status

#### QualAgua113Status

#### QualAgua114Status

#### QualAgua115Status

#### QualAgua116Status

#### QualAgua117Status

#### QualAgua118Status

#### QualAgua119Status

#### QualAgua120Status

#### QualAgua121Status

#### QualAgua122Status

#### QualAgua123Status

#### QualAgua124Status

#### QualAgua125Status

#### QualAgua126Status

#### QualAgua127Status

#### QualAgua128Status

#### QualAgua129Status

#### QualAgua130Status

#### QualAgua131Status

#### QualAgua132Status

#### QualAgua133Status

#### QualAgua134Status

#### QualAgua135Status

#### QualAgua136Status

#### QualAgua137Status

#### QualAgua138Status

#### QualAgua139Status

#### QualAgua140Status

#### QualAgua141Status

#### QualAgua142Status

#### QualAgua143Status

#### QualAgua144Status

#### QualAgua145Status

#### QualAgua146Status

#### QualAgua147Status

#### RegistroID

#### Removido

#### *classmethod* from_json(json_data: dict)

### hidro_models.str_to_datetime(date_str)
