# HidroJob (shared fields)

[← Client Models](client-models)

*Model: `HidroJob`*

Shared fields for every persistent job-queue entry.

| Field | Type | ANA | Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `ID` | `int` | — | PK | Unique job identifier. |
| `HidroTable` | `str` | — | NOT NULL | Target Hidro table and job name. |
| `Status` | `int` | — | NOT NULL | Job status.<br><strong>1</strong> &mdash; Pending.<br><strong>2</strong> &mdash; Failed.<br><strong>3</strong> &mdash; Invalid.<br><strong>4</strong> &mdash; Corrupted.<br><strong>5</strong> &mdash; Completed.<br><strong>6</strong> &mdash; Empty. |


[← Client Models](client-models)
