# Hidro Models

ORM models for the Hidro database. Field descriptions follow the ANA HIDRO 1.0 data dictionary (Manual do Usuário, Apêndice A) and the ANA Hidro WebServices payloads.

Each model is documented on its own page. Browse the [shared fields](#shared-fields) and the reference and time-series tables below.

## Relationships

```mermaid
erDiagram
    Bacia ||--o{ SubBacia : "contains"
    Bacia ||--o{ Rio : "contains"
    SubBacia ||--o{ Rio : "contains"
    Estado ||--o{ Municipio : "contains"
    Municipio ||--o{ Estacao : "locates"
    Rio ||--o{ Estacao : "on"
    Estacao ||--o{ Chuvas : "records"
    Estacao ||--o{ Cotas : "records"
    Estacao ||--o{ Vazoes : "records"
    Estacao ||--o{ ResumoDescarga : "records"
    Estacao ||--o{ Sedimentos : "records"
    Estacao ||--o{ CurvaDescarga : "records"
    Estacao ||--o{ QualAgua : "records"
    Estacao ||--o{ Granulometria : "records"
    Estacao ||--o{ PerfilTransversal : "records"
    Estacao ||--o{ Telemetria : "records"
    QualAgua ||--o{ QualAguaStatus : "status flags"
    PerfilTransversal ||--o{ PerfilTransversalVert : "verticals"
```

Cardinalities are conceptual: relationships are keyed by `EstacaoCodigo` and `RegistroID`, not database-enforced foreign keys.

## Contents

**Shared**

- [Shared fields](#shared-fields)

**Reference tables**

- [Bacia](hidro-model-basin.md)
- [SubBacia](hidro-model-subbasin.md)
- [Entidade](hidro-model-entity.md)
- [Municipio](hidro-model-township.md)
- [Rio](hidro-model-river.md)
- [Estado](hidro-model-state.md)
- [Estacao](hidro-model-station.md)

**Time-series tables**

- [Chuvas](hidro-model-rain.md)
- [Cotas](hidro-model-stage.md)
- [Vazoes](hidro-model-flowrate.md)
- [ResumoDescarga](hidro-model-dischargemeasurement.md)
- [Sedimentos](hidro-model-sediments.md)
- [CurvaDescarga](hidro-model-ratingcurve.md)
- [QualAgua](hidro-model-waterquality.md)
- [QualAguaStatus](hidro-model-waterqualitystatus.md)
- [Granulometria](hidro-model-granulometry.md)
- [PerfilTransversal](hidro-model-crosssection.md)
- [PerfilTransversalVert](hidro-model-verticalcrosssection.md)
- [Telemetria](hidro-model-telemetry.md)

## Shared fields

Audit and identity columns inherited by every persisted model.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `RegistroID` | `int` | — | PK | Unique record identifier. |
| `DataIns` | `datetime` | — | — | Date of insertion of the record. |
| `DataAlt` | `datetime` | `Data_Ultima_Alteracao` | — | Date of last modification of the record. |

---

*Generated from `hidrocli/models/hidro.py` by `hidro-docs`.*
