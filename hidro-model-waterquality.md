# QualAgua (WaterQuality)

[← Hidro Models](hidro-models)

*Model: `WaterQuality` · Table: `QualAgua`*

Water-quality measurements. Parameter columns follow the ANA codes; status flags are stored in QualAguaStatus.

## Measurement metadata

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `Data` | `datetime` | `Data_Hora_Dado` | — | Date of measurements. |
| `NivelConsistencia` | `int` | `Nilvel_ConsistÃªncia` | — | Indicates the consistency of the record.<br><strong>0</strong> &mdash; Raw.<br><strong>1</strong> &mdash; Consisted. |
| `NumMedicao` | `int` | `Num_Medicao` | — | Water-quality measurement number (1-9999). |
| `EstacaoCodigo` | `int` | `codigoestacao` | FK | Station code identifier of the record. |
| `Choveu` | `int` | `Choveu` | — | Indicates whether it rained during the measurement.<br><strong>0</strong> &mdash; No.<br><strong>1</strong> &mdash; Yes. |
| `PosHorizColeta` | `int` | `Posicao_Horizontal_Coleta` | — | Horizontal sampling position.<br><strong>1</strong> &mdash; Right bank.<br><strong>2</strong> &mdash; Centre.<br><strong>3</strong> &mdash; Left bank.<br><strong>4</strong> &mdash; Composite.<br><strong>5</strong> &mdash; Extra.<br><strong>6</strong> &mdash; Undefined.<br><strong>7</strong> &mdash; Surface.<br><strong>8</strong> &mdash; Integrated.<br><strong>9</strong> &mdash; 40%.<br><strong>10</strong> &mdash; 50%. |
| `PosVertColeta` | `int` | `Posicao_Vertical_Coleta` | — | Vertical sampling position.<br><strong>1</strong> &mdash; Undefined.<br><strong>2</strong> &mdash; Surface.<br><strong>3</strong> &mdash; Integrated.<br><strong>4</strong> &mdash; Bottom.<br><strong>5</strong> &mdash; 20%.<br><strong>6</strong> &mdash; 40%.<br><strong>7</strong> &mdash; 50%.<br><strong>8</strong> &mdash; 60%.<br><strong>9</strong> &mdash; 70%.<br><strong>10</strong> &mdash; 80%. |
| `Profundidade` | `float` | `Profundidade_m` | — | Measurement depth (m). |

## Water-quality parameters

<details>
<summary><strong>Show 145 fields</strong></summary>

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `n245T` | `float` | `100_2_4_5_t_mgl` | — | Measured concentration of 2,4,5-T (mg/l). |
| `n245TP` | `float` | `101_2_4_5_tp_mgl` | — | Measured concentration of 2,4,5-TP (mg/l). |
| `n246Triclorofenol` | `float` | `102_2_4_6_Triclorofenol_mgl` | — | Measured concentration of 2,4,6-trichlorophenol (mg/l). |
| `Acido24Diclorofenoxiacetico` | `float` | `103_Acido_2_4_Diclorofenoxiacetico_mgl` | — | Measured concentration of 2,4-dichlorophenoxyacetic acid (mg/l). |
| `Aldrin` | `float` | `104_Aldrin_mgl` | — | Measured concentration of aldrin (mg/l). |
| `AzinfosEtil` | `float` | `105_Azinfosetil_mgl` | — | Measured concentration of azinphos-ethyl (mg/l). |
| `Benzeno` | `float` | `106_Benzeno_mgl` | — | Measured concentration of benzene (mg/l). |
| `BenzoAPireno` | `float` | `107_Benzoapireno_mgl` | — | Measured concentration of benzo[a]pyrene (mg/l). |
| `BHC` | `float` | `108_BHC_mgl` | — | Measured concentration of BHC (mg/l). |
| `BifenilasPolicloradas` | `float` | `109_Bifenilaspolicloradas_mgl` | — | Measured concentration of polychlorinated biphenyls (PCBs) (mg/l). |
| `Escherichia` | `float` | `10_Escherichiacoli_ufc_100ml` | — | Measured count of Escherichia coli (UFC/100 ml). |
| `Carbaril` | `float` | `110_Carbaril_mgl` | — | Measured concentration of carbaryl (mg/l). |
| `Clordano` | `float` | `111_Clordano_mgl` | — | Measured concentration of chlordane (mg/l). |
| `DDEPP` | `float` | `112_DDEPP_mgl` | — | Measured concentration of DDE/DDD (DDEPP) (mg/l). |
| `DDT` | `float` | `113_DDT_mgl` | — | Measured concentration of DDT (mg/l). |
| `Demeton` | `float` | `114_Demeton_mgl` | — | Measured concentration of demeton (mg/l). |
| `Diazinon` | `float` | `115_Diazinon_mgl` | — | Measured concentration of diazinon (mg/l). |
| `Dieldrin` | `float` | `116_Dieldrin_mgl` | — | Measured concentration of dieldrin (mg/l). |
| `DodecacloroNonacloro` | `float` | `117_Dodecaclorononacloro_mgl` | — | Measured concentration of dodecachlor + nonachlor (mg/l). |
| `DySystonDisulfton` | `float` | `118_Dysystondisulfton_mgl` | — | Measured concentration of disulfoton (mg/l). |
| `Endossulfan` | `float` | `119_Endossulfan_mgl` | — | Measured concentration of endosulfan (mg/l). |
| `FitoplanctonQuantitativo` | `float` | `11_Fitoplancton_Quantitativo_celulas_100ml` | — | Quantitative phytoplankton count (cells/100 ml). |
| `Endrin` | `float` | `120_Endrin_mgl` | — | Measured concentration of endrin (mg/l). |
| `EpoxidoHeptacloro` | `float` | `121_Epoxidoheptacloro_mgl` | — | Measured concentration of heptachlor epoxide (mg/l). |
| `Ethion` | `float` | `122_Ethion_mgl` | — | Measured concentration of ethion (mg/l). |
| `Gution` | `float` | `123_Gution_mgl` | — | Measured concentration of guthion (mg/l). |
| `Heptacloro` | `float` | `124_Heptacloro_mgl` | — | Measured concentration of heptachlor (mg/l). |
| `Lindano` | `float` | `125_Lindano_mgl` | — | Measured concentration of lindane (mg/l). |
| `Malation` | `float` | `126_Malation_mgl` | — | Measured concentration of malathion (mg/l). |
| `MetilParation` | `float` | `127_Metilparation_mgl` | — | Measured concentration of methyl parathion (mg/l). |
| `Metoxicloro` | `float` | `128_Metoxicloro_mgl` | — | Measured concentration of methoxychlor (mg/l). |
| `Paration` | `float` | `129_Paration_mgl` | — | Measured concentration of parathion (mg/l). |
| `FosforoTotal` | `float` | `12_Fosforo_Total_mgl)` | — | Measured concentration of total phosphorus (mg/l P). |
| `Pentaclorofenol` | `float` | `130_Pentaclorofenol_mgl` | — | Measured concentration of pentachlorophenol (mg/l). |
| `Phosdrin` | `float` | `131_Phosdrin_mgl` | — | Measured concentration of mevinphos (phosdrin) (mg/l). |
| `TetracloretoCarbono` | `float` | `132_Tetra_Cloreto_Carbono_mgl` | — | Measured concentration of carbon tetrachloride (mg/l). |
| `Tetracloroeteno` | `float` | `133_Tetra_Cloro_Eteno_mgl` | — | Measured concentration of tetrachloroethene (mg/l). |
| `Toxafeno` | `float` | `134_Toxafeno_mgl` | — | Measured concentration of toxaphene (mg/l). |
| `Tricloroeteno` | `float` | `135_Tricloro_Eteno_mgl` | — | Measured concentration of trichloroethene (mg/l). |
| `Algas` | `float` | `136_Algas_n_upa_ml` | — | Measured algae count (UPA/ml). |
| `Amoniaco` | `float` | `137_Amoniaco_mgl` | — | Measured concentration of ammonia (mg/l N). |
| `BacteriasHeterotroficas` | `float` | `138_Bacterias_Heterotroficas_ufc_ml` | — | Measured count of heterotrophic bacteria (UFC/ml). |
| `CloroResidual` | `float` | `139_Cloro_Residual_mgl` | — | Measured concentration of residual chlorine (mg/l Cl). |
| `Nitratos` | `float` | `13_Nitratos_mgl_n)` | — | Measured concentration of nitrates (mg/l N). |
| `Colifagos` | `float` | `140_Colifagos_nmp_100ml` | — | Measured count of coliphages (NMP/100 ml). |
| `ContagemBacteriasPlaca` | `float` | `141_Contagem_Bacterias_Placa_ufc_ml` | — | Plate bacteria count (UFC/ml). |
| `EnteroBacteriasPatogenicas` | `float` | `142_Entero_Bacterias_Patogenicas_n_org_ml` | — | Measured count of pathogenic enterobacteria (org/ml). |
| `Fungos` | `float` | `143_Fungos_ufc_ml` | — | Measured fungi count (UFC/ml). |
| `NitrogenioAlbuminoide` | `float` | `144_Nitrogenio_Albuminoide_mgl` | — | Measured concentration of albuminoid nitrogen (mg/l). |
| `Protozoarios` | `float` | `145_Protozoarios_n_org_ml` | — | Measured protozoa count (org/ml). |
| `Salmonelas` | `float` | `146_Salmonelas_nmp_ml` | — | Measured count of salmonella (NMP/ml). |
| `ZooplanctonTotal` | `float` | `147_Zooplanctontotal_n_org_ml` | — | Total zooplankton count (org/ml). |
| `NitrogenioAmoniacal` | `float` | `14_Nitrogenio_Amoniacal_mgl` | — | Measured concentration of ammoniacal nitrogen (mg/l N). |
| `NitrogenioTotal` | `float` | `15_Nitrogenio_Total_mgl_n` | — | Measured concentration of total nitrogen (mg/l N). |
| `OrtofosfatoTotal` | `float` | `16_Ortofosfato_Total_mgl_po4` | — | Measured concentration of total orthophosphate (mg/l PO4). |
| `OD` | `float` | `17_OD_mgl_02` | — | Measured concentration of dissolved oxygen (mg/l O2). |
| `pH` | `float` | `18_PH` | — | Measured pH. |
| `SolDissolvidosTotais` | `float` | `19_Soldissolvidos_Totais_mgl` | — | Measured concentration of total dissolved solids (mg/l). |
| `AlcalinidadeTotal` | `float` | `1_Alcalinidade_Total_mgl_caco3` | — | Measured total alkalinity (mg/l CaCO3). |
| `SolSuspensaoTotais` | `float` | `20_Solsuspensao_Totais_mgl` | — | Measured concentration of total suspended solids (mg/l). |
| `TempAmostra` | `float` | `21_Temperatura_Amostra_c` | — | Measured sample temperature (C). |
| `TempAr` | `float` | `22_Tempar_c` | — | Measured air temperature (C). |
| `Transparencia` | `float` | `23_Transparencia_m` | — | Measured water transparency (m). |
| `Turbidez` | `float` | `24_Turbidez_ntu` | — | Measured water turbidity (FTU). |
| `Acidez` | `float` | `25_Acidez_mgl_caco3` | — | Measured water acidity (mg/l CaCO3). |
| `AlcalinidadeCO3` | `float` | `26_Alcalinidade_CO3_mgl` | — | Measured carbonate alkalinity (mg/l). |
| `AlcalinidadeHCO3` | `float` | `27_Alcalinidade_HCO3_mgl` | — | Measured bicarbonate alkalinity (mg/l). |
| `AlcalinidadeOH` | `float` | `28_Alcalinidade_OH_mgl` | — | Measured hydroxide alkalinity (mg/l). |
| `Aluminiodissolvido` | `float` | `29_Aluminio_Dissolvido_mgl` | — | Measured concentration of dissolved aluminium (mg/l). |
| `CarbonoOrganicoTotal` | `float` | `2_Carbono_Organico_Total_mgl` | — | Measured concentration of total organic carbon (mg/l C). |
| `Aluminio` | `float` | `30_Aluminio_mgl_al` | — | Measured concentration of aluminium (mg/l Al). |
| `AmoniaNaoIonizavel` | `float` | `31_Amonia_Nao_Ionizavel_mgl_nh3` | — | Measured concentration of un-ionized ammonia (mg/l N). |
| `Arsenio` | `float` | `32_Arsenio_mgl` | — | Measured concentration of arsenic (mg/l As). |
| `Bario` | `float` | `33_Bario_mgl_ba` | — | Measured concentration of barium (mg/l Ba). |
| `Berilio` | `float` | `34_Berilio_mgl` | — | Measured concentration of beryllium (mg/l Be). |
| `BismutoTotal` | `float` | `35_Bismuto_Total_mgl` | — | Measured concentration of total bismuth (mg/l Bi). |
| `Borodissolvido` | `float` | `36_Borodissolvido_mgl` | — | Measured concentration of dissolved boron (mg/l). |
| `Boro` | `float` | `37_Boro_mgl_b` | — | Measured concentration of boron (mg/l B). |
| `Cadmio` | `float` | `38_Cadmio_mgl_cd` | — | Measured concentration of cadmium (mg/l Cd). |
| `CalcioTotal` | `float` | `39_Calcio_Total_mgl` | — | Measured concentration of total calcium (mg/l Ca). |
| `Cloretos` | `float` | `3_Cloretos_mgl_cl` | — | Measured concentration of chlorides (mg/l Cl). |
| `Chumbo` | `float` | `40_Chumbo_mgl` | — | Measured concentration of lead (mg/l Pb). |
| `Cianetolivre` | `float` | `41_Cianeto_Livre_mgl` | — | Measured concentration of free cyanide (mg/l). |
| `Cianetos` | `float` | `42_Cianetos_mgl_cn` | — | Measured concentration of cyanides (mg/l CN). |
| `Cobalto` | `float` | `43_Cobalto_mgl_co` | — | Measured concentration of cobalt (mg/l Co). |
| `Cobredissolvido` | `float` | `44_Cobre_Dissolvido_mgl` | — | Measured concentration of dissolved copper (mg/l). |
| `Cobre` | `float` | `45_Cobre_mgl_cu` | — | Measured concentration of copper (mg/l Cu). |
| `ColiformesFecais` | `float` | `46_Coliformes_Fecais_nmp_100ml` | — | Measured count of fecal coliforms (NMP/100 ml). |
| `ColiformesTotais` | `float` | `47_Coliformes_Totais_nmp_100ml` | — | Measured count of total coliforms (NMP/100 ml). |
| `CompostosOrganoclorados` | `float` | `48_Compostos_Organo_Clorados_mgl` | — | Measured concentration of organochlorine compounds (mg/l). |
| `CompostosOrganofosforados` | `float` | `49_Compostos_Organo_Fosforados_mgl` | — | Measured concentration of organophosphorus compounds (mg/l). |
| `CondutividadeEletrica` | `float` | `50_Condutivida_de_Eletrica_us_cm_a_20c` | — | Measured electrical conductivity (uS/cm at 20 C). |
| `Cor` | `float` | `51_COR_mg_pt_col` | — | Measured colour (mg Pt/Co). |
| `CromoHexavalente` | `float` | `52_Cromo_Hexavalente_mgl` | — | Measured concentration of hexavalent chromium (mg/l Cr). |
| `CromoTotal` | `float` | `53_Cromo_Total_mgl_cr` | — | Measured concentration of total chromium (mg/l Cr). |
| `CromoTrivalente` | `float` | `54_Cromo_Trivalente_mgl` | — | Measured concentration of trivalent chromium (mg/l Cr). |
| `Densidadecianobacterias` | `float` | `55_Densidade_Ciano_Bacterias_cel_ml` | — | Measured cyanobacteria density (cells/ml). |
| `Detergentes` | `float` | `56_Detergentes_mgl_las` | — | Measured concentration of detergents (mg/l LAS). |
| `Dureza` | `float` | `57_Dureza_mgl_caco3` | — | Measured hardness (mg/l). |
| `Durezamagnesio` | `float` | `58_Dureza_Magnesio_mgl_mgco3` | — | Measured magnesium hardness (mg/l MgCO3). |
| `DurezaTotal` | `float` | `59_Dureza_Total_mgl` | — | Measured total hardness (mg/l CaCO3). |
| `ColiformesTermotolerantes` | `float` | `5_Coliformes_Termo_Tolerantes_ufc_100ml` | — | Measured count of thermotolerant coliforms (UFC/100 ml). |
| `EstreptococosFecais` | `float` | `61_Estreptococos_Fecais_nmp_100ml` | — | Measured count of fecal streptococci (NMP/100 ml). |
| `FerroDissolvido` | `float` | `62_Ferro_Dissolvido_mgl` | — | Measured concentration of dissolved iron (mg/l). |
| `FerroTotal` | `float` | `63_Ferro_Total_mgl` | — | Measured concentration of total iron (mg/l Fe). |
| `Fluoretos` | `float` | `64_Fluoretos_mgl` | — | Measured concentration of fluorides (mg/l F). |
| `FosfatoTotal` | `float` | `65_Fosfato_Total_mgl` | — | Measured concentration of total phosphate (mg/l P). |
| `Hidrocarbonetos` | `float` | `66_Hidrocarbonetos_mgl` | — | Measured concentration of hydrocarbons (mg/l). |
| `IndiceFenois` | `float` | `67_Indicefenois_mgl_c6h5oh` | — | Measured phenol index (mg/l C6H5OH). |
| `IQA` | `float` | `68_IQA` | — | Water quality index (IQA). |
| `Litio` | `float` | `69_Litio_mgl` | — | Measured concentration of lithium (mg/l Li). |
| `CondutividadeEspecifica` | `float` | `6_Condutividade_Especifica_25oc_us_cm_a_25c` | — | Measured specific conductivity (uS/cm at 25 C). |
| `MagnesioTotal` | `float` | `70_Magnesio_Total_mgl` | — | Measured concentration of total magnesium (mg/l Mg). |
| `Manganes` | `float` | `71_Manganes_mgl` | — | Measured concentration of manganese (mg/l Mn). |
| `Mercurio` | `float` | `72_Mercurio_mgl` | — | Measured concentration of mercury (mg/l Hg). |
| `Niquel` | `float` | `73_Niquel_mgl` | — | Measured concentration of nickel (mg/l Ni). |
| `Nitritos` | `float` | `74_Nitritos_mgl` | — | Measured concentration of nitrites (mg/l N). |
| `NitrogenioOrganico` | `float` | `75_Nitrogenio_Organico_mgl` | — | Measured concentration of organic nitrogen (mg/l). |
| `NitrogenioTotalKJELDAHL` | `float` | `76_Nitrogenio_Total_kjeldahl_mgl` | — | Measured concentration of total Kjeldahl nitrogen (mg/l N). |
| `OleosGraxas` | `float` | `77_Oleos_graxas_mgl` | — | Measured concentration of oils and greases (mg/l). |
| `ODsaturacao` | `float` | `78_OD_perc_saturacao` | — | Measured dissolved oxygen saturation (%). |
| `PotassioTotal` | `float` | `79_Potassio_Total_mgl` | — | Measured concentration of total potassium (mg/l K). |
| `DBO` | `float` | `7_DBO_mgl_02)` | — | Measured biochemical oxygen demand (mg/l O2). |
| `Prata` | `float` | `80_Prata_mgl` | — | Measured concentration of silver (mg/l Ag). |
| `ParametroProfundidade` | `float` | `81_Parametro_Profundidade_m` | — | Depth at which the water-quality parameter was measured (m). |
| `Selenio` | `float` | `82_Selenio_mgl` | — | Measured concentration of selenium (mg/l Se). |
| `SilicaDissolvida` | `float` | `83_Silicadissolvida_mgl` | — | Measured concentration of dissolved silica (mg/l SiO2). |
| `SodioTotal` | `float` | `84_Sodiototal_mgl` | — | Measured concentration of total sodium (mg/l Na). |
| `SolDissolvidosFixos` | `float` | `85_Soldissolvidos_Fixos_mgl_a_180c)` | — | Measured concentration of fixed dissolved solids (mg/l at 180 C). |
| `SolDissolvidosVolateis` | `float` | `86_Soldissolvidos_Volateis_mgl` | — | Measured concentration of volatile dissolved solids (mg/l). |
| `SolSuspensaoFixos` | `float` | `87_Sol_Suspensao_Fixos_mgl` | — | Measured concentration of fixed suspended solids (mg/l). |
| `SolSuspensaoVolateis` | `float` | `88_Sol_Suspensao_Volateis_mgl` | — | Measured concentration of volatile suspended solids (mg/l). |
| `SolFixos` | `float` | `89_Solfixos_mgl` | — | Measured concentration of fixed solids (mg/l). |
| `DescargaLiquida` | `float` | `8_Descarga_Liquida_m3s` | — | Measured liquid discharge (m3/s). |
| `SolSedimentaveis` | `float` | `90_Sol_sedimentaveis_mgl` | — | Measured concentration of settleable solids (mg/l). |
| `SolTotais` | `float` | `91_Sol_totais_mgl` | — | Measured concentration of total solids (mg/l). |
| `SolVolateis` | `float` | `92_Sol_Volateis_mgl` | — | Measured concentration of volatile solids (mg/l). |
| `Sulfatos` | `float` | `93_Sulfatos_mgl` | — | Measured concentration of sulfates (mg/l SO4). |
| `Sulfetos` | `float` | `94_Sulfetos_mgl` | — | Measured concentration of sulfides (mg/l S). |
| `UranioTotal` | `float` | `95_Uranio_Total_mgl` | — | Measured concentration of total uranium (mg/l U). |
| `Vanadio` | `float` | `96_Vanadio_mgl` | — | Measured concentration of vanadium (mg/l V). |
| `Zinco` | `float` | `97_Zinco_mgl` | — | Measured concentration of zinc (mg/l Zn). |
| `n11Dicloroeteno` | `float` | `98_1_1_Dicloroeteno_mgl` | — | Measured concentration of 1,1-dichloroethene (mg/l). |
| `n12Dicloroetano` | `float` | `99_1_2_Dicloroetano_mgl` | — | Measured concentration of 1,2-dichloroethane (mg/l). |
| `DQO` | `float` | `9_DQO_mgl_02)` | — | Measured chemical oxygen demand (mg/l O2). |

</details>

## Related

[Estacao](hidro-model-station) · [QualAguaStatus](hidro-model-waterqualitystatus)


[← Hidro Models](hidro-models)
