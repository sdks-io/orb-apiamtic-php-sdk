# Alert

[Alerts within Orb](/product-catalog/configuring-alerts) monitor spending,
usage, or credit balance and trigger webhooks when a threshold is exceeded.

Alerts created through the API can be scoped to either customers or subscriptions.

```php
$alertApi = $client->getAlertApi();
```

## Class Name

`AlertApi`

## Methods

* [List-Alerts](../../doc/controllers/alert.md#list-alerts)
* [Create-Customer-Alert](../../doc/controllers/alert.md#create-customer-alert)
* [Create-Customer-Alert-External-Customer-Id](../../doc/controllers/alert.md#create-customer-alert-external-customer-id)
* [Create-Subscription-Alert](../../doc/controllers/alert.md#create-subscription-alert)
* [Update-Alert](../../doc/controllers/alert.md#update-alert)
* [Trash-Alert](../../doc/controllers/alert.md#trash-alert)
* [Disable-Alert](../../doc/controllers/alert.md#disable-alert)
* [Enable-Alert](../../doc/controllers/alert.md#enable-alert)
* [Fetch-Alert](../../doc/controllers/alert.md#fetch-alert)


# List-Alerts

This endpoint returns a list of alerts within Orb.

The request must specify one of `customer_id`, `external_customer_id`, or `subscription_id`.

If querying by subscription_id, the endpoint will return the subscription level alerts as well as the plan level alerts
associated with the subscription.

The list of alerts is ordered starting from the most recently created alert.
This endpoint follows Orb's [standardized pagination format](/api-reference/pagination).

```php
function listAlerts(
    ?int $limit = 20,
    ?string $cursor = null,
    ?string $customerId = null,
    ?string $externalCustomerId = null,
    ?string $subscriptionId = null,
    ?\DateTime $createdAtGte = null,
    ?\DateTime $createdAtGt = null,
    ?\DateTime $createdAtLt = null,
    ?\DateTime $createdAtLte = null
): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `?int` | Query, Optional | **Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` |
| `cursor` | `?string` | Query, Optional | - |
| `customerId` | `?string` | Query, Optional | - |
| `externalCustomerId` | `?string` | Query, Optional | - |
| `subscriptionId` | `?string` | Query, Optional | - |
| `createdAtGte` | `?DateTime` | Query, Optional | - |
| `createdAtGt` | `?DateTime` | Query, Optional | - |
| `createdAtLt` | `?DateTime` | Query, Optional | - |
| `createdAtLte` | `?DateTime` | Query, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Alerts`](../../doc/models/alerts.md).

## Example Usage

```php
$limit = 20;

$alertApi = $client->getAlertApi();
$apiResponse = $alertApi->listAlerts($limit);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Alerts:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |
| 401 | Unauthorized | [`AuthorizationErrorException`](../../doc/models/authorization-error-exception.md) |
| 404 | Not Found | `ApiException` |
| 409 | Conflict | [`IdempotencyRequestMismatchException`](../../doc/models/idempotency-request-mismatch-exception.md) |
| 413 | Content Too Large | `ApiException` |
| 429 | Too Many Requests | [`TooManyRequestsException`](../../doc/models/too-many-requests-exception.md) |
| 500 | Internal Server Error | [`ServerErrorException`](../../doc/models/server-error-exception.md) |


# Create-Customer-Alert

This endpoint creates a new alert to monitor a customer's credit balance. There are three types of alerts that can be scoped to
customers: `credit_balance_depleted`, `credit_balance_dropped`, and `credit_balance_recovered`. Customers can have a maximum
of one of each type of alert per [credit balance currency](/product-catalog/prepurchase).
`credit_balance_dropped` alerts require a list of thresholds to be provided while `credit_balance_depleted`
and `credit_balance_recovered` alerts do not require thresholds.

```php
function createCustomerAlert(?string $customerId, CreateCustomerAlertRequestParams $body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customerId` | `?string` | Template, Required | - |
| `body` | [`CreateCustomerAlertRequestParams`](../../doc/models/create-customer-alert-request-params.md) | Body, Required | - |

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Alert`](../../doc/models/alert.md).

## Example Usage

```php
$customerId = 'customer_id8';

$body = CreateCustomerAlertRequestParamsBuilder::init(
    Type6::CREDIT_BALANCE_DROPPED,
    'currency6'
)->build();

$alertApi = $client->getAlertApi();
$apiResponse = $alertApi->createCustomerAlert(
    $customerId,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Alert:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |
| 401 | Unauthorized | [`AuthorizationErrorException`](../../doc/models/authorization-error-exception.md) |
| 404 | Not Found | `ApiException` |
| 409 | Conflict | [`IdempotencyRequestMismatchException`](../../doc/models/idempotency-request-mismatch-exception.md) |
| 413 | Content Too Large | `ApiException` |
| 429 | Too Many Requests | [`TooManyRequestsException`](../../doc/models/too-many-requests-exception.md) |
| 500 | Internal Server Error | [`ServerErrorException`](../../doc/models/server-error-exception.md) |


# Create-Customer-Alert-External-Customer-Id

This endpoint creates a new alert to monitor a customer's credit balance. There are three types of alerts that can be scoped to
customers: `credit_balance_depleted`, `credit_balance_dropped`, and `credit_balance_recovered`. Customers can have a maximum
of one of each type of alert per [credit balance currency](/product-catalog/prepurchase).
`credit_balance_dropped` alerts require a list of thresholds to be provided while `credit_balance_depleted`
and `credit_balance_recovered` alerts do not require thresholds.

```php
function createCustomerAlertExternalCustomerId(
    ?string $externalCustomerId,
    CreateCustomerAlertRequestParams $body
): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `externalCustomerId` | `?string` | Template, Required | - |
| `body` | [`CreateCustomerAlertRequestParams`](../../doc/models/create-customer-alert-request-params.md) | Body, Required | - |

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Alert`](../../doc/models/alert.md).

## Example Usage

```php
$externalCustomerId = 'external_customer_id6';

$body = CreateCustomerAlertRequestParamsBuilder::init(
    Type6::CREDIT_BALANCE_DROPPED,
    'currency6'
)->build();

$alertApi = $client->getAlertApi();
$apiResponse = $alertApi->createCustomerAlertExternalCustomerId(
    $externalCustomerId,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Alert:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |
| 401 | Unauthorized | [`AuthorizationErrorException`](../../doc/models/authorization-error-exception.md) |
| 404 | Not Found | `ApiException` |
| 409 | Conflict | [`IdempotencyRequestMismatchException`](../../doc/models/idempotency-request-mismatch-exception.md) |
| 413 | Content Too Large | `ApiException` |
| 429 | Too Many Requests | [`TooManyRequestsException`](../../doc/models/too-many-requests-exception.md) |
| 500 | Internal Server Error | [`ServerErrorException`](../../doc/models/server-error-exception.md) |


# Create-Subscription-Alert

This endpoint is used to create alerts at the subscription level.

Subscription level alerts can be one of two types: `usage_exceeded` or `cost_exceeded`. A `usage_exceeded` alert is
scoped to a particular metric and is triggered when the usage of that metric exceeds predefined thresholds during the
current billing cycle. A `cost_exceeded` alert is triggered when the total amount due during the current billing cycle surpasses
predefined thresholds. `cost_exceeded` alerts do not include burndown of pre-purchase credits. Each subscription can have one
`cost_exceeded` alert and one `usage_exceeded` alert per metric that is a part of the subscription. Alerts are triggered based
on usage or cost conditions met during the current billing cycle.

```php
function createSubscriptionAlert(
    string $subscriptionId,
    CreateSubscriptionAlertRequestParams $body
): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `subscriptionId` | `string` | Template, Required | - |
| `body` | [`CreateSubscriptionAlertRequestParams`](../../doc/models/create-subscription-alert-request-params.md) | Body, Required | - |

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Alert`](../../doc/models/alert.md).

## Example Usage

```php
$subscriptionId = 'subscription_id0';

$body = CreateSubscriptionAlertRequestParamsBuilder::init(
    [
        ThresholdBuilder::init(
            88.44
        )->build()
    ],
    Type7::USAGE_EXCEEDED
)->build();

$alertApi = $client->getAlertApi();
$apiResponse = $alertApi->createSubscriptionAlert(
    $subscriptionId,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Alert:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |
| 401 | Unauthorized | [`AuthorizationErrorException`](../../doc/models/authorization-error-exception.md) |
| 404 | Not Found | `ApiException` |
| 409 | Conflict | [`IdempotencyRequestMismatchException`](../../doc/models/idempotency-request-mismatch-exception.md) |
| 413 | Content Too Large | `ApiException` |
| 429 | Too Many Requests | [`TooManyRequestsException`](../../doc/models/too-many-requests-exception.md) |
| 500 | Internal Server Error | [`ServerErrorException`](../../doc/models/server-error-exception.md) |


# Update-Alert

This endpoint updates the thresholds of an alert.

```php
function updateAlert(string $alertConfigurationId, UpdateAlertRequestParams $body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `alertConfigurationId` | `string` | Template, Required | - |
| `body` | [`UpdateAlertRequestParams`](../../doc/models/update-alert-request-params.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Alert`](../../doc/models/alert.md).

## Example Usage

```php
$alertConfigurationId = 'alert_configuration_id8';

$body = UpdateAlertRequestParamsBuilder::init(
    [
        ThresholdBuilder::init(
            88.44
        )->build()
    ]
)->build();

$alertApi = $client->getAlertApi();
$apiResponse = $alertApi->updateAlert(
    $alertConfigurationId,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Alert:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |
| 401 | Unauthorized | [`AuthorizationErrorException`](../../doc/models/authorization-error-exception.md) |
| 404 | Not Found | `ApiException` |
| 409 | Conflict | [`IdempotencyRequestMismatchException`](../../doc/models/idempotency-request-mismatch-exception.md) |
| 413 | Content Too Large | `ApiException` |
| 429 | Too Many Requests | [`TooManyRequestsException`](../../doc/models/too-many-requests-exception.md) |
| 500 | Internal Server Error | [`ServerErrorException`](../../doc/models/server-error-exception.md) |


# Trash-Alert

This endpoint trashes a subscription- or customer-scoped alert. The alert is
soft-deleted: it stops firing immediately and no longer appears in fetch or list
responses, while the underlying record is retained internally for audit.

Plan-level alerts cannot be trashed via the API — disable them instead
(`POST /v1/alerts/{alert_configuration_id}/disable`). Their removal would need to be
unwound from every subscription the alert was propagated to, which isn't supported yet.

```php
function trashAlert(string $alertConfigurationId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `alertConfigurationId` | `string` | Template, Required | - |

## Response Type

**204**: No Content

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$alertConfigurationId = 'alert_configuration_id8';

$alertApi = $client->getAlertApi();
$apiResponse = $alertApi->trashAlert($alertConfigurationId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'void:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |
| 401 | Unauthorized | [`AuthorizationErrorException`](../../doc/models/authorization-error-exception.md) |
| 404 | Not Found | `ApiException` |
| 409 | Conflict | [`IdempotencyRequestMismatchException`](../../doc/models/idempotency-request-mismatch-exception.md) |
| 413 | Content Too Large | `ApiException` |
| 429 | Too Many Requests | [`TooManyRequestsException`](../../doc/models/too-many-requests-exception.md) |
| 500 | Internal Server Error | [`ServerErrorException`](../../doc/models/server-error-exception.md) |


# Disable-Alert

This endpoint allows you to disable an alert. To disable a plan-level alert for a specific subscription, you must include
the `subscription_id`. The `subscription_id` is not required for customer or subscription level alerts.

```php
function disableAlert(string $alertConfigurationId, ?string $subscriptionId = null): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `alertConfigurationId` | `string` | Template, Required | - |
| `subscriptionId` | `?string` | Query, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Alert`](../../doc/models/alert.md).

## Example Usage

```php
$alertConfigurationId = 'alert_configuration_id8';

$alertApi = $client->getAlertApi();
$apiResponse = $alertApi->disableAlert($alertConfigurationId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Alert:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |
| 401 | Unauthorized | [`AuthorizationErrorException`](../../doc/models/authorization-error-exception.md) |
| 404 | Not Found | `ApiException` |
| 409 | Conflict | [`IdempotencyRequestMismatchException`](../../doc/models/idempotency-request-mismatch-exception.md) |
| 413 | Content Too Large | `ApiException` |
| 429 | Too Many Requests | [`TooManyRequestsException`](../../doc/models/too-many-requests-exception.md) |
| 500 | Internal Server Error | [`ServerErrorException`](../../doc/models/server-error-exception.md) |


# Enable-Alert

This endpoint allows you to enable an alert. To enable a plan-level alert for a specific subscription, you must include
the `subscription_id`. The `subscription_id` is not required for customer or subscription level alerts.

```php
function enableAlert(string $alertConfigurationId, ?string $subscriptionId = null): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `alertConfigurationId` | `string` | Template, Required | - |
| `subscriptionId` | `?string` | Query, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Alert`](../../doc/models/alert.md).

## Example Usage

```php
$alertConfigurationId = 'alert_configuration_id8';

$alertApi = $client->getAlertApi();
$apiResponse = $alertApi->enableAlert($alertConfigurationId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Alert:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |
| 401 | Unauthorized | [`AuthorizationErrorException`](../../doc/models/authorization-error-exception.md) |
| 404 | Not Found | `ApiException` |
| 409 | Conflict | [`IdempotencyRequestMismatchException`](../../doc/models/idempotency-request-mismatch-exception.md) |
| 413 | Content Too Large | `ApiException` |
| 429 | Too Many Requests | [`TooManyRequestsException`](../../doc/models/too-many-requests-exception.md) |
| 500 | Internal Server Error | [`ServerErrorException`](../../doc/models/server-error-exception.md) |


# Fetch-Alert

This endpoint retrieves an alert by its ID.

```php
function fetchAlert(string $alertId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `alertId` | `string` | Template, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Alert`](../../doc/models/alert.md).

## Example Usage

```php
$alertId = 'alert_id6';

$alertApi = $client->getAlertApi();
$apiResponse = $alertApi->fetchAlert($alertId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Alert:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |
| 401 | Unauthorized | [`AuthorizationErrorException`](../../doc/models/authorization-error-exception.md) |
| 404 | Not Found | `ApiException` |
| 409 | Conflict | [`IdempotencyRequestMismatchException`](../../doc/models/idempotency-request-mismatch-exception.md) |
| 413 | Content Too Large | `ApiException` |
| 429 | Too Many Requests | [`TooManyRequestsException`](../../doc/models/too-many-requests-exception.md) |
| 500 | Internal Server Error | [`ServerErrorException`](../../doc/models/server-error-exception.md) |

