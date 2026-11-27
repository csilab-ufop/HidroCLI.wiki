# Municipio (Township)

[← Hidro Models](hidro-models)

*Model: `Township` · Table: `Municipio`*

Municipalities.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `Nome` | `str` | `Municipio_Nome` | — | Name of the town. |
| `Codigo` | `int` | `codigomunicipio` | UQ | Unique identifier of the town on Hidro. |
| `CodigoIBGE` | `int` | `Municipio_Codigo_IBGE` | — | Identifier of the town based on IBGE. |
| `EstadoCodigo` | `int` | `Estado_Codigo` | FK | Identifier of the state which the town belongs to. |

## Related

[Estado](hidro-model-state) · [Estacao](hidro-model-station)


[← Hidro Models](hidro-models)
