# PerfilTransversal (CrossSection)

[← Hidro Models](hidro-models)

*Model: `CrossSection` · Table: `PerfilTransversal`*

Cross-section surveys.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `ANA_RegistroID` | `float` | `Registro_ID` | — | ANA record identifier used as the external business key. |
| `EstacaoCodigo` | `int` | `codigoestacao` | FK | Station code identifier of the record. |
| `NivelConsistencia` | `int` | `Nivel_Consistencia` | — | Indicates the consistency of the record.<br><strong>0</strong> &mdash; Raw.<br><strong>1</strong> &mdash; Consisted. |
| `Data` | `datetime` | `Data_Hora_Medicao` | — | Date of measurements. |
| `NumLevantamento` | `int` | `Num_Levantamento` | — | Cross-section survey number. |
| `TipoSecao` | `int` | `Tipo_Secao` | — | Cross-section type.<br><strong>1</strong> &mdash; Gauge.<br><strong>2</strong> &mdash; Measurement. |
| `NumVerticais` | `int` | `Num_Verticais` | — | Number of measured verticals. |
| `DistanciaPIPF` | `float` | `Distancia_pipf` | — | Distance between the initial (PI) and final (PF) points of the profile (m); PI is on the left bank and PF on the right bank. |
| `EixoXDistMaxima` | `float` | `Eixo_X_Dist_Maxima` | — | Maximum X-axis distance of the cross-section (m). |
| `EixoXDistMinima` | `float` | `Eixo_X_Dist_Minima` | — | Minimum X-axis distance of the cross-section (m). |
| `EixoYCotaMaxima` | `float` | `Eixo_Y_Cota_Maxima` | — | Maximum Y-axis stage of the cross-section (cm). |
| `EixoYCotaMinima` | `float` | `Eixo_Y_Cota_Minima` | — | Minimum Y-axis stage of the cross-section (cm). |
| `ElmGeomPassoCota` | `float` | `Elm_Geom_Passo_Cota` | — | Stage step used for the geometric profile elements (cm). |
| `Observacoes` | `str` | `Observacoes` | — | Observations about the cross-section measurement. |

## Related

[Estacao](hidro-model-station) · [PerfilTransversalVert](hidro-model-verticalcrosssection)


[← Hidro Models](hidro-models)
