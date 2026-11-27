# Rio (River)

[← Hidro Models](hidro-models)

*Model: `River` · Table: `Rio`*

Rivers.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `Nome` | `str` | `Nome_Rio` | — | The name of the river. |
| `Codigo` | `int` | `codigorio` | UQ | Unique identifier of the river. |
| `Jurisdicao` | `int` | `Rio_Jurisdicao` | — | River jurisdiction.<br><strong>1</strong> &mdash; Federal<br><strong>2</strong> &mdash; State<br><strong>3</strong> &mdash; Undefined. |
| `BaciaCodigo` | `int` | `Bacia_Codigo` | FK | Identifier of which basin the given river belongs. |
| `SubBaciaCodigo` | `int` | `Sub_Bacia_Codigo` | FK | Identifier of which sub-basin the given river belongs. |

## Related

[Bacia](hidro-model-basin) · [Estacao](hidro-model-station) · [SubBacia](hidro-model-subbasin)


[← Hidro Models](hidro-models)
