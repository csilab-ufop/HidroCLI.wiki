# Chuvas (Rain)

[← Hidro Models](hidro-models)

*Model: `Rain` · Table: `Chuvas`*

Monthly rainfall records with daily totals and status flags.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `Data` | `datetime` | `Data_Hora_Dado` | — | Date of measurements. |
| `DiaMaxima` | `int` | `Dia_Maxima` | — | Day where rained most. |
| `Maxima` | `float` | `Maxima` | — | Maximum daily rainfall in the month (mm). |
| `MaximaStatus` | `int` | `Maxima_Status` | — | Indicate availability, precision and reliability of maximum value.<br><strong>0</strong> &mdash; No value.<br><strong>1</strong> &mdash; Real value.<br><strong>2</strong> &mdash; Estimated value.<br><strong>3</strong> &mdash; Doubtful value.<br><strong>4</strong> &mdash; Accumulated value. |
| `NivelConsistencia` | `int` | `Nivel_Consistencia` | — | Indicates the consistency of the record.<br><strong>0</strong> &mdash; Raw.<br><strong>1</strong> &mdash; Consisted. |
| `NumDiasDeChuva` | `int` | `Numero_Dias_de_Chuva` | — | Number of rainy days in the month. |
| `NumDiasDeChuvaStatus` | `int` | `Numero_Dias_de_Chuva_Status` | — | Indicate availability, precision and reliability of rain days.<br><strong>0</strong> &mdash; No value.<br><strong>1</strong> &mdash; Real value.<br><strong>2</strong> &mdash; Estimated value.<br><strong>3</strong> &mdash; Doubtful value.<br><strong>4</strong> &mdash; Accumulated value. |
| `TipoMedicaoChuvas` | `int` | `Tipo_Medicao_Chuvas` | — | Indicates the measurement procedure.<br><strong>1</strong> &mdash; Pluviometry.<br><strong>2</strong> &mdash; Pluviograph.<br><strong>3</strong> &mdash; Data logger. |
| `Total` | `float` | `Total` | — | Total rainfall in the month (mm). |
| `TotalAnual` | `float` | `Total_Anual` | — | Total rainfall in the year (mm). |
| `TotalAnualStatus` | `int` | `Total_Anual_Status` | — | Indicate availability, precision and reliability of total year value of rain.<br><strong>0</strong> &mdash; No value.<br><strong>1</strong> &mdash; Real value.<br><strong>2</strong> &mdash; Estimated value.<br><strong>3</strong> &mdash; Doubtful value.<br><strong>4</strong> &mdash; Accumulated value. |
| `TotalStatus` | `int` | `Total_Status` | — | Indicate availability, precision and reliability of month value of rain.<br><strong>0</strong> &mdash; No value.<br><strong>1</strong> &mdash; Real value.<br><strong>2</strong> &mdash; Estimated value.<br><strong>3</strong> &mdash; Doubtful value.<br><strong>4</strong> &mdash; Accumulated value. |
| `EstacaoCodigo` | `int` | `codigoestacao` | FK | Station code identifier of the record. |

## Generated columns

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `Chuva01`..`Chuva31` | `float` | — | — | Daily rainfall for days 1–31 of the month (mm). |
| `Chuva01Status`..`Chuva31Status` | `int` | — | — | Status flag for each daily rainfall value. |

## Related

[Estacao](hidro-model-station)


[← Hidro Models](hidro-models)
