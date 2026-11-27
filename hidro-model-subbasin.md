# SubBacia (SubBasin)

[← Hidro Models](hidro-models)

*Model: `SubBasin` · Table: `SubBacia`*

Hydrographic sub-basins.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `Nome` | `str` | `Sub_Bacia_Nome` | — | Name of the hydrographic sub-basin. |
| `Codigo` | `int` | `codigosubbacia` | UQ | Unique identifier of hydrographic sub-basin. |
| `BaciaCodigo` | `int` | `Bacia_Codigo` | FK | Identifier of which basin the given sub-basin belongs. |

## Related

[Bacia](hidro-model-basin) · [Estacao](hidro-model-station) · [Rio](hidro-model-river)


[← Hidro Models](hidro-models)
