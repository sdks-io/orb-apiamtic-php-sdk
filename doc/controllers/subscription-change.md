# Subscription Change

```php
$subscriptionChangeApi = $client->getSubscriptionChangeApi();
```

## Class Name

`SubscriptionChangeApi`

## Methods

* [List-Subscription-Changes](../../doc/controllers/subscription-change.md#list-subscription-changes)
* [Fetch-Subscription-Change](../../doc/controllers/subscription-change.md#fetch-subscription-change)
* [Apply-Subscription-Change](../../doc/controllers/subscription-change.md#apply-subscription-change)
* [Cancel-Subscription-Change](../../doc/controllers/subscription-change.md#cancel-subscription-change)


# List-Subscription-Changes

This endpoint returns a list of pending subscription changes for a customer. Use the
[Fetch Subscription Change](fetch-subscription-change) endpoint to retrieve the expected subscription state
after the pending change is applied.

```php
function listSubscriptionChanges(
    ?int $limit = 20,
    ?string $cursor = null,
    ?string $customerId = null,
    ?string $externalCustomerId = null,
    ?string $status = null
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
| `status` | [`?string(Status12)`](../../doc/models/status-12.md) | Query, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SubscriptionChangeListResponses`](../../doc/models/subscription-change-list-responses.md).

## Example Usage

```php
$limit = 20;

$subscriptionChangeApi = $client->getSubscriptionChangeApi();
$apiResponse = $subscriptionChangeApi->listSubscriptionChanges($limit);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SubscriptionChangeListResponses:';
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


# Fetch-Subscription-Change

This endpoint returns a subscription change given an identifier.

A subscription change is created by including `Create-Pending-Subscription-Change: True` in the header of
a subscription mutation API call (e.g. [create subscription endpoint](/api-reference/subscription/create-subscription),
[schedule plan change endpoint](/api-reference/subscription/schedule-plan-change), ...). The subscription change
will be referenced by the `pending_subscription_change` field in the response.

```php
function fetchSubscriptionChange(string $subscriptionChangeId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `subscriptionChangeId` | `string` | Template, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SubscriptionChangeResponse`](../../doc/models/subscription-change-response.md).

## Example Usage

```php
$subscriptionChangeId = 'subscription_change_id8';

$subscriptionChangeApi = $client->getSubscriptionChangeApi();
$apiResponse = $subscriptionChangeApi->fetchSubscriptionChange($subscriptionChangeId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SubscriptionChangeResponse:';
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


# Apply-Subscription-Change

Apply a subscription change to perform the intended action. If a positive amount is passed with a request to
this endpoint, any eligible invoices that were created will be issued immediately if they only contain in-advance fees.

```php
function applySubscriptionChange(string $subscriptionChangeId, ?ApplyParams $body = null): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `subscriptionChangeId` | `string` | Template, Required | - |
| `body` | [`?ApplyParams`](../../doc/models/apply-params.md) | Body, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SubscriptionChangeResponse`](../../doc/models/subscription-change-response.md).

## Example Usage

```php
$subscriptionChangeId = 'subscription_change_id8';

$subscriptionChangeApi = $client->getSubscriptionChangeApi();
$apiResponse = $subscriptionChangeApi->applySubscriptionChange($subscriptionChangeId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SubscriptionChangeResponse:';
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


# Cancel-Subscription-Change

Cancel a subscription change. The change can no longer be applied. A subscription can only have one "pending" change at a
time - use this endpoint to cancel an existing change before creating a new one.

```php
function cancelSubscriptionChange(string $subscriptionChangeId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `subscriptionChangeId` | `string` | Template, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SubscriptionChangeResponse`](../../doc/models/subscription-change-response.md).

## Example Usage

```php
$subscriptionChangeId = 'subscription_change_id8';

$subscriptionChangeApi = $client->getSubscriptionChangeApi();
$apiResponse = $subscriptionChangeApi->cancelSubscriptionChange($subscriptionChangeId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SubscriptionChangeResponse:';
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

