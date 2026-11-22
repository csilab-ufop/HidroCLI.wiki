# Token

[← Client Models](client-models)

*Model: `Token`*

Cached access token and expiration; reused while valid.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `RegistroID` | `int` | — | PK | Unique record identifier. |
| `CredentialID` | `int` | — | FK · NOT NULL | Foreign key to the credentials used to obtain the token. |
| `Token` | `str` | — | — | ANA API access token. |
| `Expires` | `datetime` | — | — | Token expiration time. |


[← Client Models](client-models)
