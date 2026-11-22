# PerfilTransversalVert (VerticalCrossSection)

[← Hidro Models](hidro-models)

*Model: `VerticalCrossSection` · Table: `PerfilTransversalVert`*

Vertical measurements within cross-section surveys.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `PerfilTransversalID` | `int` | — | FK · NOT NULL | Foreign key to PerfilTransversal.RegistroID. |
| `Cota` | `float` | — | — | Stage of the vertical (cm). |
| `Distancia` | `float` | — | — | Distance of the vertical from the initial point (m). |

## Related

[PerfilTransversal](hidro-model-crosssection)


[← Hidro Models](hidro-models)
