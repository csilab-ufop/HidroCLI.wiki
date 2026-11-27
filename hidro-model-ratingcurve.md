# CurvaDescarga (RatingCurve)

[← Hidro Models](hidro-models)

*Model: `RatingCurve` · Table: `CurvaDescarga`*

Stage-discharge rating curves, equations, and validity periods.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `CoefA` | `float` | `Coef_a` | — | Coefficient of the exponential equation. |
| `CoefH0` | `float` | `Coef_h0` | — | Coefficient of the exponential equation. |
| `CoefN` | `float` | `Coef_n` | — | Coefficient of the exponential equation. |
| `CoefA0` | `float` | `Coefa_0` | — | Coefficient of the polynomial equation (linear, parabolic or cubic). |
| `CoefA1` | `float` | `Coefa_1` | — | Coefficient of the polynomial equation (linear, parabolic or cubic). |
| `CoefA2` | `float` | `Coefa_2` | — | Coefficient of the polynomial equation (linear, parabolic or cubic). |
| `CoefA3` | `float` | `Coefa_3` | — | Coefficient of the polynomial equation (linear, parabolic or cubic). |
| `CotaMaxima` | `float` | `Cota_Maxima` | — | Maximum stage valid for the rating curve (cm). |
| `CotaMinima` | `float` | `Cota_Minima` | — | Minimum stage valid for the rating curve (cm). |
| `NivelConsistencia` | `int` | `Nivel_Consistencia` | — | Indicates the consistency of the record.<br><strong>0</strong> &mdash; Raw.<br><strong>1</strong> &mdash; Consisted. |
| `NumeroCurva` | `str` | `Numero_Curva` | — | Number that identifies the rating curve, e.g. 1/2, 2/2, 3/4. |
| `PeriodoValidadeFim` | `datetime` | `Periodo_Validade_Fim` | — | Final date of validity of the rating curve. |
| `PeriodoValidadeInicio` | `datetime` | `Periodo_Validade_Inicio` | — | Initial date of validity of the rating curve. |
| `TabelaPassoCota` | `float` | `Tabela_Passo_Cota` | — | Amount to be added incrementally to the minimum stage to obtain<br>the stages from the rating curve table (cm). |
| `TipoCurva` | `int` | `Tipo_Curva` | — | Indicates whether the curve should be represented by an equation or<br>by a discharge table.<br><strong>1</strong> &mdash; Equation.<br><strong>2</strong> &mdash; Table. |
| `TipoEquacao` | `int` | `Tipo_Equacao` | — | Indicates the type of equation that represents the curve (in the case that the<br>curve is represented by an equation).<br><strong>1</strong> &mdash; Power.<br><strong>2</strong> &mdash; Linear.<br><strong>3</strong> &mdash; Parabolic.<br><strong>4</strong> &mdash; Cubic. |
| `EstacaoCodigo` | `int` | `codigoestacao` | FK | Station code identifier of the record. |

## Related

[Estacao](hidro-model-station)


[← Hidro Models](hidro-models)
