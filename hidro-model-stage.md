# Cotas (Stage)

[← Hidro Models](hidro-models)

*Model: `Stage` · Table: `Cotas`*

Monthly stage (water-level) records with daily values and status flags.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `Data` | `datetime` | `Data_Hora_Dado` | — | Date of measurements. |
| `DiaMaxima` | `int` | `Dia_Maxima` | — | Day with maximum measured stage value. |
| `DiaMinima` | `int` | `Dia_Minima` | — | Day with minimum measured stage value. |
| `Maxima` | `float` | `Maxima` | — | Maximum measured stage value in the month. |
| `MaximaStatus` | `int` | `Maxima_Status` | — | Indicate availability, precision and reliability of the value.<br><strong>0</strong> &mdash; No value.<br><strong>1</strong> &mdash; Real value.<br><strong>2</strong> &mdash; Estimated value.<br><strong>3</strong> &mdash; Doubtful value.<br><strong>4</strong> &mdash; Dry gauge. |
| `Media` | `float` | `Media` | — | Average measured stage value in the month. |
| `MediaAnual` | `float` | `Media_Anual` | — | Average measured stage value in the year. |
| `MediaAnualStatus` | `int` | `Media_Anual_Status` | — | Indicate availability, precision and reliability of the value.<br><strong>0</strong> &mdash; No value.<br><strong>1</strong> &mdash; Real value.<br><strong>2</strong> &mdash; Estimated value.<br><strong>3</strong> &mdash; Doubtful value.<br><strong>4</strong> &mdash; Dry gauge. |
| `MediaStatus` | `int` | `Media_Status` | — | Indicate availability, precision and reliability of the value.<br><strong>0</strong> &mdash; No value.<br><strong>1</strong> &mdash; Real value.<br><strong>2</strong> &mdash; Estimated value.<br><strong>3</strong> &mdash; Doubtful value.<br><strong>4</strong> &mdash; Dry gauge. |
| `MediaDiaria` | `int` | `Mediadiaria` | — | Indicates whether the measurement is a daily average.<br><strong>0</strong> &mdash; No (instantaneous).<br><strong>1</strong> &mdash; Yes (daily average). |
| `Minima` | `float` | `Minima` | — | Minimum measured stage value in the month. |
| `MinimaStatus` | `int` | `Minima_Status` | — | Indicate availability, precision and reliability of the value.<br><strong>0</strong> &mdash; No value.<br><strong>1</strong> &mdash; Real value.<br><strong>2</strong> &mdash; Estimated value.<br><strong>3</strong> &mdash; Doubtful value.<br><strong>4</strong> &mdash; Dry gauge. |
| `TipoMedicaoCotas` | `int` | `Tipo_Medicao_Cotas` | — | Indicates measurement procedure.<br><strong>1</strong> &mdash; Scale.<br><strong>2</strong> &mdash; Linigraph.<br><strong>3</strong> &mdash; Data logger. |
| `EstacaoCodigo` | `int` | `codigoestacao` | FK | Station code identifier of the record. |
| `NivelConsistencia` | `int` | `nivelconsistencia` | — | Indicates the consistency of the record.<br><strong>0</strong> &mdash; Raw.<br><strong>1</strong> &mdash; Consisted. |

## Generated columns

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `Cota01`..`Cota31` | `float` | — | — | Daily stage for days 1–31 of the month (cm). |
| `Cota01Status`..`Cota31Status` | `int` | — | — | Status flag for each daily stage value. |

## Related

[Estacao](hidro-model-station)


[← Hidro Models](hidro-models)
