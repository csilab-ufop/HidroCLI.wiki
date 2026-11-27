# Estado (State)

[← Hidro Models](hidro-models)

*Model: `State` · Table: `Estado`*

States and other South American countries.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `Nome` | `str` | `Estado_Nome` | — | Name of the state. |
| `Sigla` | `str` | `Estado_Sigla` | UQ | Acronym of the state. |
| `Codigo` | `int` | `codigouf` | UQ | Unique identifier of the state on Hidro. |
| `CodigoIBGE` | `int` | `Estado_Codigo_IBGE` | — | Identifier of the state on IBGE. |

## Related

[Estacao](hidro-model-station) · [Municipio](hidro-model-township)


[← Hidro Models](hidro-models)
