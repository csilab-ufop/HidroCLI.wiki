# Granulometria (Granulometry)

[← Hidro Models](hidro-models)

*Model: `Granulometry` · Table: `Granulometria`*

Granulometric analyses of bed material, bed load, and suspended sediment.

## Sampling metadata

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `EstacaoCodigo` | `int` | `codigoestacao` | FK | Station code identifier of the record. |
| `NivelConsistencia` | `int` | `Nivel_Consistencia` | — | Indicates the consistency of the record.<br><strong>0</strong> &mdash; Raw.<br><strong>1</strong> &mdash; Consisted. |
| `Data` | `datetime` | `Data_Dado` | — | Date of measurements. |
| `HoraInicial` | `datetime` | `Hora_Inicial` | — | Initial time of the granulometry sampling. |
| `HoraFinal` | `datetime` | `Hora_Final` | — | Final time of the granulometry sampling. |
| `Cota` | `float` | `Cota_cm` | — | Stage during sampling (cm). |
| `Largura` | `float` | `Largura_m` | — | River width during sampling (m). |
| `TipoAmostra` | `int` | `Tipo_Amostra` | — | ANA sample-type code. |
| `TipoColeta` | `str` | `Tipo_Coleta` | — | Sampling method (for example IIL, IID, Fundo or Integrada). |
| `TipoEquip` | `str` | `Tipo_Equip` | — | Sampling equipment (for example D-49, DH-48 or Rock Island). |
| `ProfTotal` | `float` | `Prof_Total_m` | — | Total sampling depth (m). |
| `OrdemColeta` | `int` | `Ordem_Coleta` | — | Order of the sample in the sampling campaign. |
| `DistPTOInicial` | `float` | `Dist_Pto_Inicial_m` | — | Distance from the initial point to the sampling point (m). |
| `ChuvaUlt48` | `int` | `Chuva_Ult_48h` | — | ANA flag indicating whether it rained in the 48 hours before sampling. |

## Bed material (`MatFundo*`)

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `MatFundo15_9` | `float` | `MatFundo_15_9_mm` | — | Percentage of bed material finer than 15.9 mm. |
| `MatFundo8_0` | `float` | `MatFundo_8_0_mm` | — | Percentage of bed material finer than 8.0 mm. |
| `MatFundo4_0` | `float` | `MatFundo_4_0_mm` | — | Percentage of bed material finer than 4.0 mm. |
| `MatFundo2_0` | `float` | `MatFundo_2_0_mm` | — | Percentage of bed material finer than 2.0 mm. |
| `MatFundo1_0` | `float` | `MatFundo_1_0_mm` | — | Percentage of bed material finer than 1.0 mm. |
| `MatFundo0_5` | `float` | `MatFundo_0_5_mm` | — | Percentage of bed material finer than 0.5 mm. |
| `MatFundo0_25` | `float` | `MatFundo_0_25_mm` | — | Percentage of bed material finer than 0.25 mm. |
| `MatFundo0_125` | `float` | `MatFundo_0_125_mm` | — | Percentage of bed material finer than 0.125 mm. |
| `MatFundo0_0625` | `float` | `MatFundo_0_625_mm` | — | Percentage of bed material finer than 0.0625 mm. |
| `MatFundoArgila` | `float` | `MatFundo_Argila_%` | — | Percentage of clay in the bed-material sample. |
| `MatFundoSilte` | `float` | `MatFundo_Silte_%` | — | Percentage of silt in the bed-material sample. |
| `MatFundoAreia` | `float` | `MatFundo_Areia_%` | — | Percentage of sand in the bed-material sample. |
| `MatFundoPedregulho` | `float` | `MatFundo_Pedregulho_%` | — | Percentage of gravel in the bed-material sample. |
| `MatFundo0_0_a_0_0156` | `float` | `MatFundo_0_0_a_0_0156_mm` | — | Percentage of bed material in the 0.0-0.0156 mm grain-size range. |
| `MatFundo0_0157_a_0_02` | `float` | `MatFundo_0_0157_a_0_02_mm` | — | Percentage of bed material in the 0.0157-0.02 mm grain-size range. |
| `MatFundo0_0201_a_0_0625` | `float` | `MatFundo_0_0201_a_0_0625_mm` | — | Percentage of bed material in the 0.0201-0.0625 mm grain-size range. |
| `MatFundo0_0626_a_0_1250` | `float` | `MatFundo_0_0626_a_0_1250_mm` | — | Percentage of bed material in the 0.0626-0.1250 mm grain-size range. |
| `MatFundo0_1251_a_0_25` | `float` | `MatFundo_0_1251_a_0_25_mm` | — | Percentage of bed material in the 0.1251-0.25 mm grain-size range. |
| `MatFundo0_2501_a_0_5` | `float` | `MatFundo_0_2501_a_0_5_mm` | — | Percentage of bed material in the 0.2501-0.5 mm grain-size range. |
| `MatFundo0_501_a_1_0` | `float` | `MatFundo_0_501_a_1_0_mm` | — | Percentage of bed material in the 0.501-1.0 mm grain-size range. |
| `MatFundo1_0001_a_2_0` | `float` | `MatFundo_1_0001_a_2_0_mm` | — | Percentage of bed material in the 1.0001-2.0 mm grain-size range. |
| `MatFundo2_0001_a_4_0` | `float` | `MatFundo_2_0001_a_4_0_mm` | — | Percentage of bed material in the 2.0001-4.0 mm grain-size range. |
| `MatFundo4_0001_a_8_0` | `float` | `MatFundo_4_0001_a_8_0_mm` | — | Percentage of bed material in the 4.0001-8.0 mm grain-size range. |
| `MatFundo8_0001_a_16_000` | `float` | `MatFundo_8_0001_a_16_000_mm` | — | Percentage of bed material in the 8.0001-16.000 mm grain-size range. |
| `MatFundoD10` | `float` | `MatFundo_D10_mm` | — | Bed material grain diameter at which 10% of the sample is finer (mm). |
| `MatFundoD16` | `float` | `MatFundo_D16_mm` | — | Bed material grain diameter at which 16% of the sample is finer (mm). |
| `MatFundoD35` | `float` | `MatFundo_D35_mm` | — | Bed material grain diameter at which 35% of the sample is finer (mm). |
| `MatFundoD50` | `float` | `MatFundo_D50_mm` | — | Bed material grain diameter at which 50% of the sample is finer (mm). |
| `MatFundoD65` | `float` | `MatFundo_D65_mm` | — | Bed material grain diameter at which 65% of the sample is finer (mm). |
| `MatFundoD84` | `float` | `MatFundo_D84_mm` | — | Bed material grain diameter at which 84% of the sample is finer (mm). |
| `MatFundoD90` | `float` | `MatFundo_D90_mm` | — | Bed material grain diameter at which 90% of the sample is finer (mm). |

## Bed load (`MatArraste*`)

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `MatArrasteVazao` | `float` | `MatArraste_Vazao_m3_s` | — | Flow rate during bed-load sampling (m3/s). |
| `MatArrasteLargRio` | `float` | `MatArraste_LargRio_m` | — | River width at the bed-load sampling section (m). |
| `MatArrasteLargEquip` | `float` | `MatArraste_LargEquip_m` | — | Width of the bed-load sampler (m). |
| `MatArrastePesoMat` | `float` | `MatArraste_PesoMat_g` | — | Mass of bed-load material collected (g). |
| `MatArrasteVelMedia` | `float` | `MatArraste_VelMedia_m_s` | — | Mean water velocity during bed-load sampling (m/s). |
| `MatArrasteTempAgua` | `float` | `MatArraste_TempAgua_C` | — | Water temperature during bed-load sampling (C). |
| `MatArrasteTempAr` | `float` | `MatArraste_TempAr_C` | — | Air temperature during bed-load sampling (C). |
| `MatArrasteTempoColeta` | `float` | `MatArraste_TempoColeta_min` | — | Bed-load sampling duration (min). |
| `MatArrasteArraste` | `float` | `MatArraste_Arraste_t_dia` | — | Bed-load transport rate (t/day). |
| `MatArraste15_9` | `float` | `MatArraste_15_9_mm` | — | Percentage of bed load finer than 15.9 mm. |
| `MatArraste8_0` | `float` | `MatArraste_8_0_mm` | — | Percentage of bed load finer than 8.0 mm. |
| `MatArraste4_0` | `float` | `MatArraste_4_0_mm` | — | Percentage of bed load finer than 4.0 mm. |
| `MatArraste2_0` | `float` | `MatArraste_2_0_mm` | — | Percentage of bed load finer than 2.0 mm. |
| `MatArraste1_0` | `float` | `MatArraste_1_0_mm` | — | Percentage of bed load finer than 1.0 mm. |
| `MatArraste0_5` | `float` | `MatArraste_0_5_mm` | — | Percentage of bed load finer than 0.5 mm. |
| `MatArraste0_25` | `float` | `MatArraste_0_25_mm` | — | Percentage of bed load finer than 0.25 mm. |
| `MatArraste0_125` | `float` | `MatArraste_0_125_mm` | — | Percentage of bed load finer than 0.125 mm. |
| `MatArraste0_0625` | `float` | `MatArraste_0_0625_mm` | — | Percentage of bed load finer than 0.0625 mm. |
| `MatArrasteArgila` | `float` | `MatArraste_Argila_%` | — | Percentage of clay in the bed-load sample. |
| `MatArrasteSilte` | `float` | `MatArraste_Silte_%` | — | Percentage of silt in the bed-load sample. |
| `MatArrasteAreia` | `float` | `MatArraste_Areia_%` | — | Percentage of sand in the bed-load sample. |
| `MatArrastePedregulho` | `float` | `MatArraste_Pedregulho_%` | — | Percentage of gravel in the bed-load sample. |
| `MatArraste0_0_a_0_0156` | `float` | `MatArraste_0_0_a_0_0156_mm` | — | Percentage of bed load in the 0.0-0.0156 mm grain-size range. |
| `MatArraste0_0157_a_0_02` | `float` | `MatArraste_0_0157_a_0_02_mm` | — | Percentage of bed load in the 0.0157-0.02 mm grain-size range. |
| `MatArraste0_0201_a_0_0625` | `float` | `MatArraste_0_0201_a_0_0625_mm` | — | Percentage of bed load in the 0.0201-0.0625 mm grain-size range. |
| `MatArraste0_0626_a_0_1250` | `float` | `MatArraste_0_0626_a_0_1250_mm` | — | Percentage of bed load in the 0.0626-0.1250 mm grain-size range. |
| `MatArraste0_1251_a_0_25` | `float` | `MatArraste_0_1251_a_0_25_mm` | — | Percentage of bed load in the 0.1251-0.25 mm grain-size range. |
| `MatArraste0_2501_a_0_5` | `float` | `MatArraste_0_2501_a_0_5_mm` | — | Percentage of bed load in the 0.2501-0.5 mm grain-size range. |
| `MatArraste0_501_a_1_0` | `float` | `MatArraste_0_501_a_1_0_mm` | — | Percentage of bed load in the 0.501-1.0 mm grain-size range. |
| `MatArraste1_0001_a_2_0` | `float` | `MatArraste_1_0001_a_2_0_mm` | — | Percentage of bed load in the 1.0001-2.0 mm grain-size range. |
| `MatArraste2_0001_a_4_0` | `float` | `MatArraste_2_0001_a_4_0_mm` | — | Percentage of bed load in the 2.0001-4.0 mm grain-size range. |
| `MatArraste4_0001_a_8_0` | `float` | `MatArraste_4_0001_a_8_0_mm` | — | Percentage of bed load in the 4.0001-8.0 mm grain-size range. |
| `MatArraste8_0001_a_16_000` | `float` | `MatArraste_8_0001_a_16_000_mm` | — | Percentage of bed load in the 8.0001-16.000 mm grain-size range. |
| `MatArrasteD10` | `float` | `MatArraste_D10_mm` | — | Bed load grain diameter at which 10% of the sample is finer (mm). |
| `MatArrasteD16` | `float` | `MatArraste_D16_mm` | — | Bed load grain diameter at which 16% of the sample is finer (mm). |
| `MatArrasteD35` | `float` | `MatArraste_D35_mm` | — | Bed load grain diameter at which 35% of the sample is finer (mm). |
| `MatArrasteD50` | `float` | `MatArraste_D50_mm` | — | Bed load grain diameter at which 50% of the sample is finer (mm). |
| `MatArrasteD65` | `float` | `MatArraste_D65_mm` | — | Bed load grain diameter at which 65% of the sample is finer (mm). |
| `MatArrasteD84` | `float` | `MatArraste_D84_mm` | — | Bed load grain diameter at which 84% of the sample is finer (mm). |
| `MatArrasteD90` | `float` | `MatArraste_D90_mm` | — | Bed load grain diameter at which 90% of the sample is finer (mm). |

## Suspended sediment (`MatSusp*`)

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `MatSusp15_9` | `float` | `MatSusp_15_9_mm` | — | Percentage of suspended sediment finer than 15.9 mm. |
| `MatSusp8_0` | `float` | `MatSusp_8_0_mm` | — | Percentage of suspended sediment finer than 8.0 mm. |
| `MatSusp4_0` | `float` | `MatSusp_4_0_mm` | — | Percentage of suspended sediment finer than 4.0 mm. |
| `MatSusp2_0` | `float` | `MatSusp_2_0_mm` | — | Percentage of suspended sediment finer than 2.0 mm. |
| `MatSusp1_0` | `float` | `MatSusp_1_0_mm` | — | Percentage of suspended sediment finer than 1.0 mm. |
| `MatSusp0_5` | `float` | `MatSusp_0_5_mm` | — | Percentage of suspended sediment finer than 0.5 mm. |
| `MatSusp0_25` | `float` | `MatSusp_0_25_mm` | — | Percentage of suspended sediment finer than 0.25 mm. |
| `MatSusp0_125` | `float` | `MatSusp_0_125_mm` | — | Percentage of suspended sediment finer than 0.125 mm. |
| `MatSusp0_0625` | `float` | `MatSusp_0_0625_mm` | — | Percentage of suspended sediment finer than 0.0625 mm. |
| `MatSuspArgila` | `float` | `MatSusp_Argila_%` | — | Percentage of clay in the suspended-sediment sample. |
| `MatSuspSilte` | `float` | `MatSusp_Silte_%` | — | Percentage of silt in the suspended-sediment sample. |
| `MatSuspAreia` | `float` | `MatSusp_Areia_%` | — | Percentage of sand in the suspended-sediment sample. |
| `MatSuspPedregulho` | `float` | `MatSusp_Pedregulho_%` | — | Percentage of gravel in the suspended-sediment sample. |
| `MatSusp0_0_a_0_0156` | `float` | `MatSusp_0_0_a_0_0156_mm` | — | Percentage of suspended sediment in the 0.0-0.0156 mm grain-size range. |
| `MatSusp0_0157_a_0_02` | `float` | `MatSusp_0_0157_a_0_02_mm` | — | Percentage of suspended sediment in the 0.0157-0.02 mm grain-size range. |
| `MatSusp0_0201_a_0_0625` | `float` | `MatSusp_0_0201_a_0_0625_mm` | — | Percentage of suspended sediment in the 0.0201-0.0625 mm grain-size range. |
| `MatSusp0_0626_a_0_1250` | `float` | `MatSusp_0_0626_a_0_1250_mm` | — | Percentage of suspended sediment in the 0.0626-0.1250 mm grain-size range. |
| `MatSusp0_1251_a_0_25` | `float` | `MatSusp_0_1251_a_0_25_mm` | — | Percentage of suspended sediment in the 0.1251-0.25 mm grain-size range. |
| `MatSusp0_2501_a_0_5` | `float` | `MatSusp_0_2501_a_0_5_mm` | — | Percentage of suspended sediment in the 0.2501-0.5 mm grain-size range. |
| `MatSusp0_501_a_1_0` | `float` | `MatSusp_0_501_a_1_0_mm` | — | Percentage of suspended sediment in the 0.501-1.0 mm grain-size range. |
| `MatSusp1_0001_a_2_0` | `float` | `MatSusp_1_0001_a_2_0_mm` | — | Percentage of suspended sediment in the 1.0001-2.0 mm grain-size range. |
| `MatSusp2_0001_a_4_0` | `float` | `MatSusp_2_0001_a_4_0_mm` | — | Percentage of suspended sediment in the 2.0001-4.0 mm grain-size range. |
| `MatSusp4_0001_a_8_0` | `float` | `MatSusp_4_0001_a_8_0_mm` | — | Percentage of suspended sediment in the 4.0001-8.0 mm grain-size range. |
| `MatSusp8_0001_a_16_000` | `float` | `MatSusp_8_0001_a_16_000_mm` | — | Percentage of suspended sediment in the 8.0001-16.000 mm grain-size range. |
| `MatSuspD10` | `float` | `MatSusp_D10_mm` | — | Suspended sediment grain diameter at which 10% of the sample is finer (mm). |
| `MatSuspD16` | `float` | `MatSusp_D16_mm` | — | Suspended sediment grain diameter at which 16% of the sample is finer (mm). |
| `MatSuspD35` | `float` | `MatSusp_D35_mm` | — | Suspended sediment grain diameter at which 35% of the sample is finer (mm). |
| `MatSuspD50` | `float` | `MatSusp_D50_mm` | — | Suspended sediment grain diameter at which 50% of the sample is finer (mm). |
| `MatSuspD65` | `float` | `MatSusp_D65_mm` | — | Suspended sediment grain diameter at which 65% of the sample is finer (mm). |
| `MatSuspD84` | `float` | `MatSusp_D84_mm` | — | Suspended sediment grain diameter at which 84% of the sample is finer (mm). |
| `MatSuspD90` | `float` | `MatSusp_D90_mm` | — | Suspended sediment grain diameter at which 90% of the sample is finer (mm). |

## Related

[Estacao](hidro-model-station)


[← Hidro Models](hidro-models)
