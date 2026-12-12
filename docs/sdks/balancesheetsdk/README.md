# Accounting.BalanceSheet

## Overview

### Available Operations

* [get](#get) - Get BalanceSheet

## get

Get BalanceSheet

### Example Usage

<!-- UsageSnippet language="python" operationID="accounting.balanceSheetOne" method="get" path="/accounting/balance-sheet" -->
```python
import apideck_unify
from apideck_unify import Apideck
import os


with Apideck(
    consumer_id="test-consumer",
    app_id="dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    api_key=os.getenv("APIDECK_API_KEY"),
) as apideck:

    res = apideck.accounting.balance_sheet.get(service_id="salesforce", company_id="12345", pass_through={
        "search": "San Francisco",
    }, filter_={
        "start_date": "2021-01-01",
        "end_date": "2021-12-31",
        "period_count": 3,
        "period_type": apideck_unify.PeriodType.MONTH,
    }, raw=False)

    assert res.get_balance_sheet_response is not None

    # Handle response
    print(res.get_balance_sheet_response)

```

### Parameters

| Parameter                                                                                                                                                                                                                                   | Type                                                                                                                                                                                                                                        | Required                                                                                                                                                                                                                                    | Description                                                                                                                                                                                                                                 | Example                                                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `consumer_id`                                                                                                                                                                                                                               | *Optional[str]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | ID of the consumer which you want to get or push data from                                                                                                                                                                                  | test-consumer                                                                                                                                                                                                                               |
| `app_id`                                                                                                                                                                                                                                    | *Optional[str]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | The ID of your Unify application                                                                                                                                                                                                            | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                                                                                                                                                                     |
| `service_id`                                                                                                                                                                                                                                | *Optional[str]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | Provide the service id you want to call (e.g., pipedrive). Required when the consumer has more than one usable connection for this Unified API; without it the request is rejected with a 400 listing the service ids of those connections. | salesforce                                                                                                                                                                                                                                  |
| `company_id`                                                                                                                                                                                                                                | *Optional[str]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | The ID of the company to scope requests to. For connectors that support multi-company, this overrides the default company configured in connection settings.                                                                                | 12345                                                                                                                                                                                                                                       |
| `pass_through`                                                                                                                                                                                                                              | Dict[str, *Any*]                                                                                                                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                                                                          | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads                                                                                           | {<br/>"search": "San Francisco"<br/>}                                                                                                                                                                                                       |
| `filter_`                                                                                                                                                                                                                                   | [Optional[models.BalanceSheetFilter]](../../models/balancesheetfilter.md)                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                                                                          | Apply filters                                                                                                                                                                                                                               | {<br/>"start_date": "2021-01-01",<br/>"end_date": "2021-12-31",<br/>"period_count": 3,<br/>"period_type": "month",<br/>"location_id": "123",<br/>"accounting_method": "accrual"<br/>}                                                       |
| `raw`                                                                                                                                                                                                                                       | *Optional[bool]*                                                                                                                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                                                                          | Include raw response. Mostly used for debugging purposes                                                                                                                                                                                    |                                                                                                                                                                                                                                             |
| `retries`                                                                                                                                                                                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                                                                          | Configuration to override the default retry behavior of the client.                                                                                                                                                                         |                                                                                                                                                                                                                                             |

### Response

**[models.AccountingBalanceSheetOneResponse](../../models/accountingbalancesheetoneresponse.md)**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| models.BadRequestResponse       | 400                             | application/json                |
| models.UnauthorizedResponse     | 401                             | application/json                |
| models.PaymentRequiredResponse  | 402                             | application/json                |
| models.NotFoundResponse         | 404                             | application/json                |
| models.MethodNotAllowedResponse | 405                             | application/json                |
| models.UnprocessableResponse    | 422                             | application/json                |
| models.APIError                 | 4XX, 5XX                        | \*/\*                           |