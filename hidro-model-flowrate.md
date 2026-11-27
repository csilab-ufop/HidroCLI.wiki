# Vazoes (FlowRate)

[← Hidro Models](hidro-models)

*Model: `FlowRate` · Table: `Vazoes`*

Monthly flow-rate records with daily values and status flags.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `EstacaoCodigo` | `int` | `codigoestacao` | FK | Station code identifier of the record. |
| `NivelConsistencia` | `int` | `Nivel_Consistencia` | — | Indicates the consistency of the record.<br><strong>0</strong> &mdash; Raw.<br><strong>1</strong> &mdash; Consisted. |
| `Data` | `datetime` | `Data_Hora_Dado` | — | Date of measurements. |
| `MediaDiaria` | `int` | `Mediadiaria` | — | Indicates whether the measurement is a daily average.<br><strong>0</strong> &mdash; No (instantaneous).<br><strong>1</strong> &mdash; Yes (daily average). |
| `MetodoObtencaoVazoes` | `int` | `Metodo_Obtencao_Vazoes` | — | Indicates how the flow rate was obtained.<br><strong>1</strong> &mdash; Rating curve.<br><strong>2</strong> &mdash; Transfer.<br><strong>3</strong> &mdash; Sum.<br><strong>4</strong> &mdash; ADCP. |
| `Maxima` | `float` | `Maxima` | — | Maximum flow rate in the month (m3/s). |
| `Minima` | `float` | `Minima` | — | Minimum flow rate in the month (m3/s). |
| `Media` | `float` | `Media` | — | Average flow rate in the month (m3/s). |
| `DiaMaxima` | `int` | `Dia_Maxima` | — | Day of the month when the maximum flow rate occurred. |
| `DiaMinima` | `int` | `Dia_Minima` | — | Day of the month when the minimum flow rate occurred. |
| `MaximaStatus` | `int` | `Maxima_Status` | — | Indicate availability, precision and reliability of the value.<br><strong>0</strong> &mdash; No value.<br><strong>1</strong> &mdash; Real value.<br><strong>2</strong> &mdash; Estimated value.<br><strong>3</strong> &mdash; Doubtful value.<br><strong>4</strong> &mdash; Dry gauge. |
| `MinimaStatus` | `int` | `Minima_Status` | — | Indicate availability, precision and reliability of the value.<br><strong>0</strong> &mdash; No value.<br><strong>1</strong> &mdash; Real value.<br><strong>2</strong> &mdash; Estimated value.<br><strong>3</strong> &mdash; Doubtful value.<br><strong>4</strong> &mdash; Dry gauge. |
| `MediaStatus` | `int` | `Media_Status` | — | Indicate availability, precision and reliability of the value.<br><strong>0</strong> &mdash; No value.<br><strong>1</strong> &mdash; Real value.<br><strong>2</strong> &mdash; Estimated value.<br><strong>3</strong> &mdash; Doubtful value.<br><strong>4</strong> &mdash; Dry gauge. |
| `MediaAnual` | `float` | `Media_Anual` | — | Average flow rate in the year (m3/s). |
| `MediaAnualStatus` | `int` | `Media_Anual_Status` | — | Indicate availability, precision and reliability of the value.<br><strong>0</strong> &mdash; No value.<br><strong>1</strong> &mdash; Real value.<br><strong>2</strong> &mdash; Estimated value.<br><strong>3</strong> &mdash; Doubtful value.<br><strong>4</strong> &mdash; Dry gauge. |

## Generated columns

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `Vazao01`..`Vazao31` | `float` | — | — | Daily flow rate for days 1–31 of the month (m3/s). |
| `Vazao01Status`..`Vazao31Status` | `int` | — | — | Status flag for each daily flow-rate value. |

## Related

[Estacao](hidro-model-station)


[← Hidro Models](hidro-models)
