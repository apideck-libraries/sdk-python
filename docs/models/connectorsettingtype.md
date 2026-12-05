# ConnectorSettingType

The type of the setting. `copy` displays a server-derived value with a copy affordance and `info` displays guidance only. Neither accepts input.

## Example Usage

```python
from apideck_unify.models import ConnectorSettingType

value = ConnectorSettingType.TEXT
```


## Values

| Name              | Value             |
| ----------------- | ----------------- |
| `TEXT`            | text              |
| `CHECKBOX`        | checkbox          |
| `TEL`             | tel               |
| `EMAIL`           | email             |
| `URL`             | url               |
| `TEXTAREA`        | textarea          |
| `SELECT`          | select            |
| `FILTERED_SELECT` | filtered-select   |
| `MULTI_SELECT`    | multi-select      |
| `DATETIME`        | datetime          |
| `DATE`            | date              |
| `TIME`            | time              |
| `NUMBER`          | number            |
| `PASSWORD`        | password          |
| `COPY`            | copy              |
| `INFO`            | info              |