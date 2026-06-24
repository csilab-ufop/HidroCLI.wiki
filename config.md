# config module

### *class* config.HidroResource(value)

Bases: `StrEnum`

#### BASIN *= 'Bacia'*

#### ENTITY *= 'Entidade'*

#### RIVER *= 'Rio'*

#### STATE *= 'Estado'*

#### SUB_BASIN *= 'SubBacia'*

#### TOWNSHIP *= 'Municipio'*

#### get_endpoint()

#### get_model()

### *class* config.JobConfig(value)

Bases: `StrEnum`

#### CROSS_SECTION *= 'PerfilTransversal'*

#### DISCHARGE_FLOW *= 'CurvaDescarga'*

#### DISCHARGE_SUMMARY *= 'ResumoDescarga'*

#### FLOW_RATE *= 'Vazoes'*

#### GRANULOMETRY *= 'Granulometria'*

#### RAIN *= 'Chuvas'*

#### SEDIMENTS *= 'Sedimentos'*

#### STAGE *= 'Cotas'*

#### STATION *= 'Estacao'*

#### WATER_QUALITY *= 'QualAgua'*

#### get_endpoint()

#### get_hidro_model()

#### get_job_model()
