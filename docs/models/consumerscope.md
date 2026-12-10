# ConsumerScope

Which consumers the webhook receives events for. `all`: every consumer. `included`: only the consumers linked to the webhook (see `/webhook/webhooks/{id}/consumers`); with no linked consumers, the webhook receives no events. `excluded`: every consumer except the linked ones; with no linked consumers, the webhook receives the events of every consumer. `included` and `excluded` are available on Enterprise plans.

## Example Usage

```python
from apideck_unify.models import ConsumerScope

value = ConsumerScope.ALL

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `ALL`      | all        |
| `INCLUDED` | included   |
| `EXCLUDED` | excluded   |