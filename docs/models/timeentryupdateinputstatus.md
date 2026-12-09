# TimeEntryUpdateInputStatus

Approval and posting status of the time entry, for systems with a time approval flow. `posted` means the accounting system has posted the time to its ledger or journals. Approved and posted time usually can no longer be changed. Most systems set the status through their own approval flow; whether it can be written depends on the connector.

## Example Usage

```python
from apideck_unify.models import TimeEntryUpdateInputStatus

value = TimeEntryUpdateInputStatus.DRAFT

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `DRAFT`            | draft              |
| `PENDING_APPROVAL` | pending_approval   |
| `APPROVED`         | approved           |
| `REJECTED`         | rejected           |
| `POSTED`           | posted             |
| `OTHER`            | other              |