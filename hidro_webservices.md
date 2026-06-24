# hidro_webservices module

### *class* hidro_webservices.HidroEndpoint(value)

Bases: `StrEnum`

#### AUTH *= '/EstacoesTelemetricas/OAUth/v1'*

#### BASIN *= '/EstacoesTelemetricas/HidroBacia/v1'*

#### CROSS_SECTION *= '/EstacoesTelemetricas/HidroSeriePerfilTransversal/v1'*

#### DISCHARGE_FLOW *= '/EstacoesTelemetricas/HidroSerieCurvaDescarga/v1'*

#### DISCHARGE_SUMMARY *= '/EstacoesTelemetricas/HidroSerieResumoDescarga/v1'*

#### ENTITY *= '/EstacoesTelemetricas/HidroEntidade/v1'*

#### FLOW_RATE *= '/EstacoesTelemetricas/HidroSerieVazao/v1'*

#### GRANULOMETRY *= '/EstacoesTelemetricas/HidroSerieGranulometria/v1'*

#### RAIN *= '/EstacoesTelemetricas/HidroSerieChuva/v1'*

#### RIVER *= '/EstacoesTelemetricas/HidroRio/v1'*

#### SEDIMENTS *= '/EstacoesTelemetricas/HidroSerieSedimentos/v1'*

#### STAGE *= '/EstacoesTelemetricas/HidroSerieCotas/v1'*

#### STATE *= '/EstacoesTelemetricas/HidroUF/v1'*

#### STATION *= '/EstacoesTelemetricas/HidroInventarioEstacoes/v1'*

#### SUB_BASIN *= '/EstacoesTelemetricas/HidroSubBacia/v1'*

#### TOWNSHIP *= '/EstacoesTelemetricas/HidroMunicipio/v1'*

#### WATER_QUALITY *= '/EstacoesTelemetricas/HidroSerieQA/v1'*

### hidro_webservices.get_file_path(endpoint: [HidroEndpoint](#hidro_webservices.HidroEndpoint), params: dict) → str

### hidro_webservices.request_data(token: str, endpoint: [HidroEndpoint](#hidro_webservices.HidroEndpoint), params: dict) -> (<class 'bool'>, <class 'dict'>)

### hidro_webservices.request_hidro_ws(endpoint, headers, params={})

### hidro_webservices.request_token(client_id: str, client_password: str, max_retries=3, retry_delay=2)
