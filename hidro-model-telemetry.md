# Telemetria (Telemetry)

[← Hidro Models](hidro-models)

*Model: `Telemetry` · Table: `Telemetria`*

Telemetric measurements, including sensor, adopted, and displayed values with status flags.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `EstacaoCodigo` | `int` | `codigoestacao` | FK | Station code identifier of the record. |
| `Data_Hora_Medicao` | `datetime` | `Data_Hora_Medicao` | — | Date and time of the measurement. |
| `Data_Atualizacao` | `datetime` | `Data_Atualizacao` | — | Date and time the measurement was last updated. |
| `Bateria` | `float` | `Bateria` | — | Battery voltage. |
| `Chuva_Acumulada` | `float` | `Chuva_Acumulada` | — | Accumulated rainfall (mm). |
| `Chuva_Acumulada_Status` | `int` | `Chuva_Acumulada_Status` | — | Availability/reliability status of accumulated rainfall. |
| `Chuva_Adotada` | `float` | `Chuva_Adotada` | — | Adopted rainfall (mm). |
| `Chuva_Adotada_Status` | `int` | `Chuva_Adotada_Status` | — | Availability/reliability status of adopted rainfall. |
| `Cota_Adotada` | `float` | `Cota_Adotada` | — | Adopted stage (cm). |
| `Cota_Adotada_Status` | `int` | `Cota_Adotada_Status` | — | Availability/reliability status of adopted stage. |
| `Cota_Display` | `float` | `Cota_Display` | — | Displayed stage (cm). |
| `Cota_Display_Status` | `int` | `Cota_Display_Status` | — | Availability/reliability status of displayed stage. |
| `Cota_Manual` | `float` | `Cota_Manual` | — | Manual stage (cm). |
| `Cota_Manual_Status` | `int` | `Cota_Manual_Status` | — | Availability/reliability status of manual stage. |
| `Cota_Sensor` | `float` | `Cota_Sensor` | — | Stage measured by the sensor (cm). |
| `Cota_Sensor_Status` | `int` | `Cota_Sensor_Status` | — | Availability/reliability status of sensor stage. |
| `Pressao_Atmosferica` | `float` | `Pressao_Atmosferica` | — | Atmospheric pressure. |
| `Pressao_Atmosferica_Status` | `int` | `Pressao_Atmosferica_Status` | — | Availability/reliability status of atmospheric pressure. |
| `Temperatura_Agua` | `float` | `Temperatura_Agua` | — | Water temperature. |
| `Temperatura_Agua_Status` | `int` | `Temperatura_Agua_Status` | — | Availability/reliability status of water temperature. |
| `Temperatura_Interna` | `float` | `Temperatura_Interna` | — | Internal temperature. |
| `Vazao_Adotada` | `float` | `Vazao_Adotada` | — | Adopted flow rate (m3/s). |
| `Vazao_Adotada_Status` | `int` | `Vazao_Adotada_Status` | — | Availability/reliability status of adopted flow rate. |

## Related

[Estacao](hidro-model-station)


[← Hidro Models](hidro-models)
