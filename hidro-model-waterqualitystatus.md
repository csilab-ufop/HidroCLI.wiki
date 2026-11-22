# QualAguaStatus (WaterQualityStatus)

[← Hidro Models](hidro-models)

*Model: `WaterQualityStatus` · Table: `QualAguaStatus`*

Status flags for each water-quality parameter.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `QualAguaID` | `int` | `QualAguaID` | FK · NOT NULL | Foreign key to the water-quality measurement. |

## Generated columns

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `QualAgua001Status`..`QualAgua147Status` | `int` | — | — | Status flag for each water-quality parameter. |

## Related

[QualAgua](hidro-model-waterquality)


[← Hidro Models](hidro-models)
