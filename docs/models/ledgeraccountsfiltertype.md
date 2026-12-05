# LedgerAccountsFilterType

Filter by account type. Supported only on a subset of connectors (e.g. QuickBooks, Intuit Enterprise Suite); connectors that do not support it reject `filter[type]` with a `400 UnsupportedFiltersError`. Returns only accounts whose `type` equals the value, so a type the connector never returns yields an empty list.

## Example Usage

```python
from apideck_unify.models import LedgerAccountsFilterType

value = LedgerAccountsFilterType.ACCOUNTS_PAYABLE

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name                    | Value                   |
| ----------------------- | ----------------------- |
| `ACCOUNTS_PAYABLE`      | accounts_payable        |
| `ACCOUNTS_RECEIVABLE`   | accounts_receivable     |
| `BALANCESHEET`          | balancesheet            |
| `BANK`                  | bank                    |
| `COSTS_OF_SALES`        | costs_of_sales          |
| `CREDIT_CARD`           | credit_card             |
| `CURRENT_ASSET`         | current_asset           |
| `CURRENT_LIABILITY`     | current_liability       |
| `EQUITY`                | equity                  |
| `EXPENSE`               | expense                 |
| `FIXED_ASSET`           | fixed_asset             |
| `NON_CURRENT_ASSET`     | non_current_asset       |
| `NON_CURRENT_LIABILITY` | non_current_liability   |
| `OTHER_ASSET`           | other_asset             |
| `OTHER_EXPENSE`         | other_expense           |
| `OTHER_INCOME`          | other_income            |
| `OTHER_LIABILITY`       | other_liability         |
| `REVENUE`               | revenue                 |
| `SALES`                 | sales                   |
| `OTHER`                 | other                   |