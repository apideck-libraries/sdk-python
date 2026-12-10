# Webhook.WebhookConsumers

## Overview

### Available Operations

* [list](#list) - List webhook consumers
* [create](#create) - Add webhook consumers
* [get](#get) - Get webhook consumer
* [delete](#delete) - Remove webhook consumer

## list

List the consumers linked to a webhook subscription, in consumer id order.

With `consumer_scope: included`, the webhook receives only the events of these consumers. With `consumer_scope: excluded`, it receives the events of every consumer except these.


### Example Usage

<!-- UsageSnippet language="python" operationID="webhook.webhookConsumersAll" method="get" path="/webhook/webhooks/{id}/consumers" -->
```python
from apideck_unify import Apideck
import os


with Apideck(
    app_id="dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    api_key=os.getenv("APIDECK_API_KEY"),
) as apideck:

    res = apideck.webhook.webhook_consumers.list(id="<id>", limit=20)

    while res is not None:
        # Handle items

        res = res.next()

```

### Parameters

| Parameter                                                                                                        | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      | Example                                                                                                          |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                             | *str*                                                                                                            | :heavy_check_mark:                                                                                               | JWT Webhook token that represents the unifiedApi and applicationId associated to the event source.               |                                                                                                                  |
| `app_id`                                                                                                         | *Optional[str]*                                                                                                  | :heavy_minus_sign:                                                                                               | The ID of your Unify application                                                                                 | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                                          |
| `cursor`                                                                                                         | *OptionalNullable[str]*                                                                                          | :heavy_minus_sign:                                                                                               | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response. |                                                                                                                  |
| `limit`                                                                                                          | *Optional[int]*                                                                                                  | :heavy_minus_sign:                                                                                               | Number of results to return. Minimum 1, Maximum 200, Default 20                                                  |                                                                                                                  |
| `retries`                                                                                                        | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                 | :heavy_minus_sign:                                                                                               | Configuration to override the default retry behavior of the client.                                              |                                                                                                                  |

### Response

**[models.WebhookWebhookConsumersAllResponse](../../models/webhookwebhookconsumersallresponse.md)**

### Errors

| Error Type                     | Status Code                    | Content Type                   |
| ------------------------------ | ------------------------------ | ------------------------------ |
| models.BadRequestResponse      | 400                            | application/json               |
| models.UnauthorizedResponse    | 401                            | application/json               |
| models.PaymentRequiredResponse | 402                            | application/json               |
| models.NotFoundResponse        | 404                            | application/json               |
| models.UnprocessableResponse   | 422                            | application/json               |
| models.APIError                | 4XX, 5XX                       | \*/\*                          |

## create

Link up to 100 consumers to a webhook subscription per request. Consumers that are already linked are not changed.

On a webhook for all consumers, linking consumers sets `consumer_scope` to `included`: from then on the webhook receives the events of its linked consumers only. On an `included` or `excluded` webhook, the scope does not change.

Available on Enterprise plans.


### Example Usage

<!-- UsageSnippet language="python" operationID="webhook.webhookConsumersAdd" method="post" path="/webhook/webhooks/{id}/consumers" -->
```python
from apideck_unify import Apideck
import os


with Apideck(
    app_id="dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    api_key=os.getenv("APIDECK_API_KEY"),
) as apideck:

    res = apideck.webhook.webhook_consumers.create(id="<id>", consumer_ids=[
        "test_consumer_id",
    ])

    assert res.add_webhook_consumers_response is not None

    # Handle response
    print(res.add_webhook_consumers_response)

```

### Parameters

| Parameter                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Required                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Example                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | *str*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | :heavy_check_mark:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | JWT Webhook token that represents the unifiedApi and applicationId associated to the event source.                                                                                                                                                                                                                                                                                                                                                                                                             |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `consumer_ids`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | List[*str*]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Consumers to link to the webhook. With `consumer_scope: included` (the default when this list is given on create, and the scope that linking sets on a webhook for all consumers), the webhook receives only the events of the linked consumers. With `consumer_scope: excluded`, it receives the events of every consumer except the linked ones. On create, not allowed with `consumer_scope: all`. Consumer ids match exactly. Adding the same consumer again has no effect. Available on Enterprise plans. | [<br/>"test_consumer_id"<br/>]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `app_id`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | *Optional[str]*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | The ID of your Unify application                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `retries`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                                                                                                                                                                                                                                                                                                                                               | :heavy_minus_sign:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Configuration to override the default retry behavior of the client.                                                                                                                                                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |

### Response

**[models.WebhookWebhookConsumersAddResponse](../../models/webhookwebhookconsumersaddresponse.md)**

### Errors

| Error Type                     | Status Code                    | Content Type                   |
| ------------------------------ | ------------------------------ | ------------------------------ |
| models.BadRequestResponse      | 400                            | application/json               |
| models.UnauthorizedResponse    | 401                            | application/json               |
| models.PaymentRequiredResponse | 402                            | application/json               |
| models.NotFoundResponse        | 404                            | application/json               |
| models.ConflictResponse        | 409                            | application/json               |
| models.UnprocessableResponse   | 422                            | application/json               |
| models.APIError                | 4XX, 5XX                       | \*/\*                          |

## get

Check whether a consumer is linked to a webhook subscription. Returns 404 when it is not.

### Example Usage

<!-- UsageSnippet language="python" operationID="webhook.webhookConsumersOne" method="get" path="/webhook/webhooks/{id}/consumers/{consumer_id}" -->
```python
from apideck_unify import Apideck
import os


with Apideck(
    app_id="dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    api_key=os.getenv("APIDECK_API_KEY"),
) as apideck:

    res = apideck.webhook.webhook_consumers.get(id="<id>", consumer_id="<id>")

    assert res.get_webhook_consumer_response is not None

    # Handle response
    print(res.get_webhook_consumer_response)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        | Example                                                                                            |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `id`                                                                                               | *str*                                                                                              | :heavy_check_mark:                                                                                 | JWT Webhook token that represents the unifiedApi and applicationId associated to the event source. |                                                                                                    |
| `consumer_id`                                                                                      | *str*                                                                                              | :heavy_check_mark:                                                                                 | ID of the consumer linked to the webhook.                                                          |                                                                                                    |
| `app_id`                                                                                           | *Optional[str]*                                                                                    | :heavy_minus_sign:                                                                                 | The ID of your Unify application                                                                   | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                            |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |                                                                                                    |

### Response

**[models.WebhookWebhookConsumersOneResponse](../../models/webhookwebhookconsumersoneresponse.md)**

### Errors

| Error Type                     | Status Code                    | Content Type                   |
| ------------------------------ | ------------------------------ | ------------------------------ |
| models.BadRequestResponse      | 400                            | application/json               |
| models.UnauthorizedResponse    | 401                            | application/json               |
| models.PaymentRequiredResponse | 402                            | application/json               |
| models.NotFoundResponse        | 404                            | application/json               |
| models.UnprocessableResponse   | 422                            | application/json               |
| models.APIError                | 4XX, 5XX                       | \*/\*                          |

## delete

Unlink a consumer from a webhook subscription. On an `included` webhook, the webhook stops receiving events of that consumer. On an `excluded` webhook, it starts receiving them again.

The `consumer_scope` does not change, also when no consumers are left: an `included` webhook then receives no events, and an `excluded` webhook receives the events of every consumer. Set `consumer_scope` to `all` to receive events of every consumer and remove the links.


### Example Usage

<!-- UsageSnippet language="python" operationID="webhook.webhookConsumersDelete" method="delete" path="/webhook/webhooks/{id}/consumers/{consumer_id}" -->
```python
from apideck_unify import Apideck
import os


with Apideck(
    app_id="dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    api_key=os.getenv("APIDECK_API_KEY"),
) as apideck:

    res = apideck.webhook.webhook_consumers.delete(id="<id>", consumer_id="<id>")

    assert res.delete_webhook_consumer_response is not None

    # Handle response
    print(res.delete_webhook_consumer_response)

```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        | Example                                                                                            |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `id`                                                                                               | *str*                                                                                              | :heavy_check_mark:                                                                                 | JWT Webhook token that represents the unifiedApi and applicationId associated to the event source. |                                                                                                    |
| `consumer_id`                                                                                      | *str*                                                                                              | :heavy_check_mark:                                                                                 | ID of the consumer linked to the webhook.                                                          |                                                                                                    |
| `app_id`                                                                                           | *Optional[str]*                                                                                    | :heavy_minus_sign:                                                                                 | The ID of your Unify application                                                                   | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                            |
| `retries`                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                   | :heavy_minus_sign:                                                                                 | Configuration to override the default retry behavior of the client.                                |                                                                                                    |

### Response

**[models.WebhookWebhookConsumersDeleteResponse](../../models/webhookwebhookconsumersdeleteresponse.md)**

### Errors

| Error Type                     | Status Code                    | Content Type                   |
| ------------------------------ | ------------------------------ | ------------------------------ |
| models.BadRequestResponse      | 400                            | application/json               |
| models.UnauthorizedResponse    | 401                            | application/json               |
| models.PaymentRequiredResponse | 402                            | application/json               |
| models.NotFoundResponse        | 404                            | application/json               |
| models.UnprocessableResponse   | 422                            | application/json               |
| models.APIError                | 4XX, 5XX                       | \*/\*                          |