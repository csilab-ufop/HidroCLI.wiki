# client module

### *class* client.Credentials(\*\*kwargs)

Bases: `Base`

#### ID

#### Password

#### RegistroID

### *class* client.HidroJob(\*\*kwargs: Any)

Bases: `Base`

#### HidroTable *= Column(None, String(), table=None, nullable=False)*

#### ID *= Column(None, Integer(), table=None, primary_key=True, nullable=False)*

#### Status *= Column(None, SmallInteger(), table=None, nullable=False)*

### *class* client.SeriesJobs(\*\*kwargs)

Bases: [`HidroJob`](#client.HidroJob)

#### FromDate

#### HidroTable

#### ID

#### StationID

#### Status

#### ToDate

#### to_params()

### *class* client.StationJobs(\*\*kwargs)

Bases: [`HidroJob`](#client.HidroJob)

#### HidroTable

#### ID

#### LastCheck

#### Status

#### UF

#### to_params()

### *class* client.Token(\*\*kwargs)

Bases: `Base`

#### CredentialID

#### Expires

#### RegistroID

#### Token
