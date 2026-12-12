# Ats.Applications

## Overview

### Available Operations

* [list](#list) - List Applications
* [create](#create) - Create Application
* [get](#get) - Get Application
* [update](#update) - Update Application
* [delete](#delete) - Delete Application

## list

List Applications

### Example Usage

<!-- UsageSnippet language="python" operationID="ats.applicationsAll" method="get" path="/ats/applications" -->
```python
from apideck_unify import Apideck
import os


with Apideck(
    consumer_id="test-consumer",
    app_id="dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    api_key=os.getenv("APIDECK_API_KEY"),
) as apideck:

    res = apideck.ats.applications.list(raw=False, service_id="salesforce", pass_through={
        "search": "San Francisco",
    }, limit=20)

    while res is not None:
        # Handle items

        res = res.next()

```

### Parameters

| Parameter                                                                                                                                                                                                                                   | Type                                                                                                                                                                                                                                        | Required                                                                                                                                                                                                                                    | Description                                                                                                                                                                                                                                 | Example                                                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `raw`                                                                                                                                                                                                                                       | *Optional[bool]*                                                                                                                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                                                                          | Include raw response. Mostly used for debugging purposes                                                                                                                                                                                    |                                                                                                                                                                                                                                             |
| `consumer_id`                                                                                                                                                                                                                               | *Optional[str]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | ID of the consumer which you want to get or push data from                                                                                                                                                                                  | test-consumer                                                                                                                                                                                                                               |
| `app_id`                                                                                                                                                                                                                                    | *Optional[str]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | The ID of your Unify application                                                                                                                                                                                                            | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                                                                                                                                                                     |
| `service_id`                                                                                                                                                                                                                                | *Optional[str]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | Provide the service id you want to call (e.g., pipedrive). Required when the consumer has more than one usable connection for this Unified API; without it the request is rejected with a 400 listing the service ids of those connections. | salesforce                                                                                                                                                                                                                                  |
| `cursor`                                                                                                                                                                                                                                    | *OptionalNullable[str]*                                                                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                                                                          | Cursor to start from. You can find cursors for next/previous pages in the meta.cursors property of the response.                                                                                                                            |                                                                                                                                                                                                                                             |
| `pass_through`                                                                                                                                                                                                                              | Dict[str, *Any*]                                                                                                                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                                                                          | Optional unmapped key/values that will be passed through to downstream as query parameters. Ie: ?pass_through[search]=leads becomes ?search=leads                                                                                           | {<br/>"search": "San Francisco"<br/>}                                                                                                                                                                                                       |
| `limit`                                                                                                                                                                                                                                     | *Optional[int]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | Number of results to return. Minimum 1, Maximum 200, Default 20                                                                                                                                                                             |                                                                                                                                                                                                                                             |
| `retries`                                                                                                                                                                                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                                                                          | Configuration to override the default retry behavior of the client.                                                                                                                                                                         |                                                                                                                                                                                                                                             |

### Response

**[models.AtsApplicationsAllResponse](../../models/atsapplicationsallresponse.md)**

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

## create

Create Application

### Example Usage

<!-- UsageSnippet language="python" operationID="ats.applicationsAdd" method="post" path="/ats/applications" -->
```python
import apideck_unify
from apideck_unify import Apideck
import os


with Apideck(
    consumer_id="test-consumer",
    app_id="dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    api_key=os.getenv("APIDECK_API_KEY"),
) as apideck:

    res = apideck.ats.applications.create(applicant_id="12345", job_id="12345", raw=False, service_id="salesforce", status=apideck_unify.ApplicationStatus.OPEN, stage={
        "id": "12345",
        "name": "12345",
    }, pass_through=[
        {
            "service_id": "<id>",
            "extend_paths": [
                {
                    "path": "$.nested.property",
                    "value": {
                        "TaxClassificationRef": {
                            "value": "EUC-99990201-V1-00020000",
                        },
                    },
                },
                {
                    "path": "$.nested.property",
                    "value": {
                        "TaxClassificationRef": {
                            "value": "EUC-99990201-V1-00020000",
                        },
                    },
                },
            ],
        },
    ])

    assert res.create_application_response is not None

    # Handle response
    print(res.create_application_response)

```

### Parameters

| Parameter                                                                                                                                                                                                                                   | Type                                                                                                                                                                                                                                        | Required                                                                                                                                                                                                                                    | Description                                                                                                                                                                                                                                 | Example                                                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `applicant_id`                                                                                                                                                                                                                              | *Nullable[str]*                                                                                                                                                                                                                             | :heavy_check_mark:                                                                                                                                                                                                                          | N/A                                                                                                                                                                                                                                         | 12345                                                                                                                                                                                                                                       |
| `job_id`                                                                                                                                                                                                                                    | *Nullable[str]*                                                                                                                                                                                                                             | :heavy_check_mark:                                                                                                                                                                                                                          | N/A                                                                                                                                                                                                                                         | 12345                                                                                                                                                                                                                                       |
| `raw`                                                                                                                                                                                                                                       | *Optional[bool]*                                                                                                                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                                                                          | Include raw response. Mostly used for debugging purposes                                                                                                                                                                                    |                                                                                                                                                                                                                                             |
| `consumer_id`                                                                                                                                                                                                                               | *Optional[str]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | ID of the consumer which you want to get or push data from                                                                                                                                                                                  | test-consumer                                                                                                                                                                                                                               |
| `app_id`                                                                                                                                                                                                                                    | *Optional[str]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | The ID of your Unify application                                                                                                                                                                                                            | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                                                                                                                                                                     |
| `service_id`                                                                                                                                                                                                                                | *Optional[str]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | Provide the service id you want to call (e.g., pipedrive). Required when the consumer has more than one usable connection for this Unified API; without it the request is rejected with a 400 listing the service ids of those connections. | salesforce                                                                                                                                                                                                                                  |
| `status`                                                                                                                                                                                                                                    | [OptionalNullable[models.ApplicationStatus]](../../models/applicationstatus.md)                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | N/A                                                                                                                                                                                                                                         | open                                                                                                                                                                                                                                        |
| `stage`                                                                                                                                                                                                                                     | [Optional[models.Stage]](../../models/stage.md)                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | N/A                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                             |
| `pass_through`                                                                                                                                                                                                                              | List[[models.PassThroughBody](../../models/passthroughbody.md)]                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | The pass_through property allows passing service-specific, custom data or structured modifications in request body when creating or updating resources.                                                                                     |                                                                                                                                                                                                                                             |
| `retries`                                                                                                                                                                                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                                                                          | Configuration to override the default retry behavior of the client.                                                                                                                                                                         |                                                                                                                                                                                                                                             |

### Response

**[models.AtsApplicationsAddResponse](../../models/atsapplicationsaddresponse.md)**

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

## get

Get Application

### Example Usage

<!-- UsageSnippet language="python" operationID="ats.applicationsOne" method="get" path="/ats/applications/{id}" -->
```python
from apideck_unify import Apideck
import os


with Apideck(
    consumer_id="test-consumer",
    app_id="dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    api_key=os.getenv("APIDECK_API_KEY"),
) as apideck:

    res = apideck.ats.applications.get(id="<id>", service_id="salesforce", raw=False)

    assert res.get_application_response is not None

    # Handle response
    print(res.get_application_response)

```

### Parameters

| Parameter                                                                                                                                                                                                                                   | Type                                                                                                                                                                                                                                        | Required                                                                                                                                                                                                                                    | Description                                                                                                                                                                                                                                 | Example                                                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                                                                                                                                        | *str*                                                                                                                                                                                                                                       | :heavy_check_mark:                                                                                                                                                                                                                          | ID of the record you are acting upon.                                                                                                                                                                                                       |                                                                                                                                                                                                                                             |
| `consumer_id`                                                                                                                                                                                                                               | *Optional[str]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | ID of the consumer which you want to get or push data from                                                                                                                                                                                  | test-consumer                                                                                                                                                                                                                               |
| `app_id`                                                                                                                                                                                                                                    | *Optional[str]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | The ID of your Unify application                                                                                                                                                                                                            | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                                                                                                                                                                     |
| `service_id`                                                                                                                                                                                                                                | *Optional[str]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | Provide the service id you want to call (e.g., pipedrive). Required when the consumer has more than one usable connection for this Unified API; without it the request is rejected with a 400 listing the service ids of those connections. | salesforce                                                                                                                                                                                                                                  |
| `raw`                                                                                                                                                                                                                                       | *Optional[bool]*                                                                                                                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                                                                          | Include raw response. Mostly used for debugging purposes                                                                                                                                                                                    |                                                                                                                                                                                                                                             |
| `retries`                                                                                                                                                                                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                                                                          | Configuration to override the default retry behavior of the client.                                                                                                                                                                         |                                                                                                                                                                                                                                             |

### Response

**[models.AtsApplicationsOneResponse](../../models/atsapplicationsoneresponse.md)**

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

## update

Update Application

### Example Usage

<!-- UsageSnippet language="python" operationID="ats.applicationsUpdate" method="patch" path="/ats/applications/{id}" -->
```python
import apideck_unify
from apideck_unify import Apideck
import os


with Apideck(
    consumer_id="test-consumer",
    app_id="dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    api_key=os.getenv("APIDECK_API_KEY"),
) as apideck:

    res = apideck.ats.applications.update(id="<id>", applicant_id="12345", job_id="12345", service_id="salesforce", raw=False, status=apideck_unify.ApplicationStatus.OPEN, stage={
        "id": "12345",
        "name": "12345",
    }, pass_through=[
        {
            "service_id": "<id>",
            "extend_paths": [
                {
                    "path": "$.nested.property",
                    "value": {
                        "TaxClassificationRef": {
                            "value": "EUC-99990201-V1-00020000",
                        },
                    },
                },
                {
                    "path": "$.nested.property",
                    "value": {
                        "TaxClassificationRef": {
                            "value": "EUC-99990201-V1-00020000",
                        },
                    },
                },
                {
                    "path": "$.nested.property",
                    "value": {
                        "TaxClassificationRef": {
                            "value": "EUC-99990201-V1-00020000",
                        },
                    },
                },
            ],
        },
        {
            "service_id": "<id>",
            "extend_paths": [
                {
                    "path": "$.nested.property",
                    "value": {
                        "TaxClassificationRef": {
                            "value": "EUC-99990201-V1-00020000",
                        },
                    },
                },
                {
                    "path": "$.nested.property",
                    "value": {
                        "TaxClassificationRef": {
                            "value": "EUC-99990201-V1-00020000",
                        },
                    },
                },
                {
                    "path": "$.nested.property",
                    "value": {
                        "TaxClassificationRef": {
                            "value": "EUC-99990201-V1-00020000",
                        },
                    },
                },
            ],
        },
        {
            "service_id": "<id>",
            "extend_paths": [
                {
                    "path": "$.nested.property",
                    "value": {
                        "TaxClassificationRef": {
                            "value": "EUC-99990201-V1-00020000",
                        },
                    },
                },
                {
                    "path": "$.nested.property",
                    "value": {
                        "TaxClassificationRef": {
                            "value": "EUC-99990201-V1-00020000",
                        },
                    },
                },
                {
                    "path": "$.nested.property",
                    "value": {
                        "TaxClassificationRef": {
                            "value": "EUC-99990201-V1-00020000",
                        },
                    },
                },
            ],
        },
    ])

    assert res.update_application_response is not None

    # Handle response
    print(res.update_application_response)

```

### Parameters

| Parameter                                                                                                                                                                                                                                   | Type                                                                                                                                                                                                                                        | Required                                                                                                                                                                                                                                    | Description                                                                                                                                                                                                                                 | Example                                                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                                                                                                                                        | *str*                                                                                                                                                                                                                                       | :heavy_check_mark:                                                                                                                                                                                                                          | ID of the record you are acting upon.                                                                                                                                                                                                       |                                                                                                                                                                                                                                             |
| `applicant_id`                                                                                                                                                                                                                              | *Nullable[str]*                                                                                                                                                                                                                             | :heavy_check_mark:                                                                                                                                                                                                                          | N/A                                                                                                                                                                                                                                         | 12345                                                                                                                                                                                                                                       |
| `job_id`                                                                                                                                                                                                                                    | *Nullable[str]*                                                                                                                                                                                                                             | :heavy_check_mark:                                                                                                                                                                                                                          | N/A                                                                                                                                                                                                                                         | 12345                                                                                                                                                                                                                                       |
| `consumer_id`                                                                                                                                                                                                                               | *Optional[str]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | ID of the consumer which you want to get or push data from                                                                                                                                                                                  | test-consumer                                                                                                                                                                                                                               |
| `app_id`                                                                                                                                                                                                                                    | *Optional[str]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | The ID of your Unify application                                                                                                                                                                                                            | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                                                                                                                                                                     |
| `service_id`                                                                                                                                                                                                                                | *Optional[str]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | Provide the service id you want to call (e.g., pipedrive). Required when the consumer has more than one usable connection for this Unified API; without it the request is rejected with a 400 listing the service ids of those connections. | salesforce                                                                                                                                                                                                                                  |
| `raw`                                                                                                                                                                                                                                       | *Optional[bool]*                                                                                                                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                                                                          | Include raw response. Mostly used for debugging purposes                                                                                                                                                                                    |                                                                                                                                                                                                                                             |
| `status`                                                                                                                                                                                                                                    | [OptionalNullable[models.ApplicationStatus]](../../models/applicationstatus.md)                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | N/A                                                                                                                                                                                                                                         | open                                                                                                                                                                                                                                        |
| `stage`                                                                                                                                                                                                                                     | [Optional[models.Stage]](../../models/stage.md)                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | N/A                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                             |
| `pass_through`                                                                                                                                                                                                                              | List[[models.PassThroughBody](../../models/passthroughbody.md)]                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | The pass_through property allows passing service-specific, custom data or structured modifications in request body when creating or updating resources.                                                                                     |                                                                                                                                                                                                                                             |
| `retries`                                                                                                                                                                                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                                                                          | Configuration to override the default retry behavior of the client.                                                                                                                                                                         |                                                                                                                                                                                                                                             |

### Response

**[models.AtsApplicationsUpdateResponse](../../models/atsapplicationsupdateresponse.md)**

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

## delete

Delete Application

### Example Usage

<!-- UsageSnippet language="python" operationID="ats.applicationsDelete" method="delete" path="/ats/applications/{id}" -->
```python
from apideck_unify import Apideck
import os


with Apideck(
    consumer_id="test-consumer",
    app_id="dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX",
    api_key=os.getenv("APIDECK_API_KEY"),
) as apideck:

    res = apideck.ats.applications.delete(id="<id>", service_id="salesforce", raw=False)

    assert res.delete_application_response is not None

    # Handle response
    print(res.delete_application_response)

```

### Parameters

| Parameter                                                                                                                                                                                                                                   | Type                                                                                                                                                                                                                                        | Required                                                                                                                                                                                                                                    | Description                                                                                                                                                                                                                                 | Example                                                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                                                                                                                                        | *str*                                                                                                                                                                                                                                       | :heavy_check_mark:                                                                                                                                                                                                                          | ID of the record you are acting upon.                                                                                                                                                                                                       |                                                                                                                                                                                                                                             |
| `consumer_id`                                                                                                                                                                                                                               | *Optional[str]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | ID of the consumer which you want to get or push data from                                                                                                                                                                                  | test-consumer                                                                                                                                                                                                                               |
| `app_id`                                                                                                                                                                                                                                    | *Optional[str]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | The ID of your Unify application                                                                                                                                                                                                            | dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX                                                                                                                                                                                                     |
| `service_id`                                                                                                                                                                                                                                | *Optional[str]*                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                          | Provide the service id you want to call (e.g., pipedrive). Required when the consumer has more than one usable connection for this Unified API; without it the request is rejected with a 400 listing the service ids of those connections. | salesforce                                                                                                                                                                                                                                  |
| `raw`                                                                                                                                                                                                                                       | *Optional[bool]*                                                                                                                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                                                                          | Include raw response. Mostly used for debugging purposes                                                                                                                                                                                    |                                                                                                                                                                                                                                             |
| `retries`                                                                                                                                                                                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                                                                          | Configuration to override the default retry behavior of the client.                                                                                                                                                                         |                                                                                                                                                                                                                                             |

### Response

**[models.AtsApplicationsDeleteResponse](../../models/atsapplicationsdeleteresponse.md)**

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