# Sedimentos (Sediments)

[← Hidro Models](hidro-models)

*Model: `Sediments` · Table: `Sedimentos`*

Sediment measurements and their corresponding liquid-discharge data.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `AreaMolhada` | `float` | `Area_Molhada` | — | Wet area of the corresponding discharge measurement (m2). |
| `ConcentracaoMatSuspensao` | `float` | `Concentracao_PPM` | — | Sediment concentration by water volume (mg/l) measured in a determined cross-section of a river. |
| `ConcentracaoDaAmostraExtra` | `float` | `Concentracao_da_Amostra_Extra` | — | Sediment concentration of the extra sample (mg/l) measured in a determined cross-section of a river. |
| `CondutividadeEletrica` | `float` | `Condutividade_Eletrica` | — | Electrical conductivity (uS/cm at 20 C). |
| `Cota` | `float` | `Cota_cm` | — | Associated stage of the corresponding discharge flow measurement (cm). |
| `CotaDeMedicao` | `float` | `Cota_de_Mediacao` | — | Stage at the sediment sampling cross-section (cm). |
| `Data` | `datetime` | `Data_Hora_Dado` | — | Date of the sediment measurement. |
| `DataLiq` | `datetime` | `Data_Hora_Medicao_Liquida` | — | Date of the corresponding liquid discharge measurement. |
| `Largura` | `float` | `Largura` | — | Width of the measurement (m). |
| `NivelConsistencia` | `int` | `Nivel_Consistencia` | — | Indicates the consistency of the record.<br><strong>0</strong> &mdash; Raw.<br><strong>1</strong> &mdash; Consisted. |
| `NumMedicao` | `int` | `Numero_Medicao` | — | Sediment measurement number. |
| `NumMedicaoLiq` | `int` | `Numero_Medicao_Liquida` | — | Number of the corresponding liquid discharge measurement. |
| `Observacoes` | `str` | `Observacoes` | — | Observations about the measurement. |
| `TemperaturaDaAgua` | `float` | `Temperatura_da_Agua` | — | Temperature of the water in Celsius measured with manual thermometer<br>in contact with water sample in situ. |
| `Vazao` | `float` | `Vazao_m3_s` | — | Flow of the corresponding liquid discharge measurement (m3/s). |
| `Velmedia` | `float` | `Vel_Media` | — | Mean velocity of the corresponding liquid discharge measurement (m/s). |
| `EstacaoCodigo` | `int` | `codigoestacao` | FK | Station code identifier of the record. |

## Related

[Estacao](hidro-model-station)


[← Hidro Models](hidro-models)
