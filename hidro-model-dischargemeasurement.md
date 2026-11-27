# ResumoDescarga (DischargeMeasurement)

[← Hidro Models](hidro-models)

*Model: `DischargeMeasurement` · Table: `ResumoDescarga`*

Liquid-discharge measurement summaries.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `AreaMolhada` | `float` | `Area_Molhada (m2)` | — | Wet area of the measurement (m2). |
| `Cota` | `float` | `Cota (cm)` | — | Stage associated with the discharge measurement (cm). |
| `Data` | `datetime` | `Data_Hora_Dado` | — | Date of the measurement. |
| `Largura` | `float` | `Largura (m)` | — | Width of the measurement (m). |
| `NivelConsistencia` | `int` | `Nivel_Consistencia` | — | Indicates the consistency of the record.<br><strong>0</strong> &mdash; Raw.<br><strong>1</strong> &mdash; Consisted. |
| `Profundidade` | `float` | `Profundidade (m)` | — | Depth of the measurement (m). |
| `Vazao` | `float` | `Vazao (m3/s)` | — | Measured flow rate (m3/s). |
| `VelMedia` | `float` | `Vel_Media (m/s)` | — | Mean velocity of the measurement (m/s). |
| `EstacaoCodigo` | `int` | `codigoestacao` | FK | Station code identifier of the record. |

## Related

[Estacao](hidro-model-station)


[← Hidro Models](hidro-models)
