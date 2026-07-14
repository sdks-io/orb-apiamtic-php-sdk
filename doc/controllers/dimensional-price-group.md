# Dimensional Price Group

```php
$dimensionalPriceGroupApi = $client->getDimensionalPriceGroupApi();
```

## Class Name

`DimensionalPriceGroupApi`

## Methods

* [List-Dimensional-Price-Groups](../../doc/controllers/dimensional-price-group.md#list-dimensional-price-groups)
* [Create-Dimensional-Price-Group](../../doc/controllers/dimensional-price-group.md#create-dimensional-price-group)
* [Fetch-Dimensional-Price-Group-External-Id](../../doc/controllers/dimensional-price-group.md#fetch-dimensional-price-group-external-id)
* [Update-Dimensional-Price-Group-External](../../doc/controllers/dimensional-price-group.md#update-dimensional-price-group-external)
* [Fetch-Dimensional-Price-Group](../../doc/controllers/dimensional-price-group.md#fetch-dimensional-price-group)
* [Update-Dimensional-Price-Group](../../doc/controllers/dimensional-price-group.md#update-dimensional-price-group)


# List-Dimensional-Price-Groups

```php
function listDimensionalPriceGroups(?int $limit = 20, ?string $cursor = null): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `?int` | Query, Optional | **Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` |
| `cursor` | `?string` | Query, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DimensionalPriceGroups`](../../doc/models/dimensional-price-groups.md).

## Example Usage

```php
$limit = 20;

$dimensionalPriceGroupApi = $client->getDimensionalPriceGroupApi();
$apiResponse = $dimensionalPriceGroupApi->listDimensionalPriceGroups($limit);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DimensionalPriceGroups:';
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


# Create-Dimensional-Price-Group

A dimensional price group is used to partition the result of a billable metric by a set of dimensions. Prices in a
price group must specify the partition used to derive their usage.

For example, suppose we have a billable metric that measures the number of widgets used and we want to charge differently
depending on the color of the widget. We can create a price group with a dimension "color" and two prices: one that
charges \$10 per red widget and one that charges \$20 per blue widget.

```php
function createDimensionalPriceGroup(NewDimensionalPriceGroup $body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`NewDimensionalPriceGroup`](../../doc/models/new-dimensional-price-group.md) | Body, Required | - |

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DimensionalPriceGroup`](../../doc/models/dimensional-price-group.md).

## Example Usage

```php
$body = NewDimensionalPriceGroupBuilder::init(
    'name6',
    [
        'region',
        'instance_type'
    ],
    'billable_metric_id6'
)->build();

$dimensionalPriceGroupApi = $client->getDimensionalPriceGroupApi();
$apiResponse = $dimensionalPriceGroupApi->createDimensionalPriceGroup($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DimensionalPriceGroup:';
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


# Fetch-Dimensional-Price-Group-External-Id

```php
function fetchDimensionalPriceGroupExternalId(string $externalDimensionalPriceGroupId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `externalDimensionalPriceGroupId` | `string` | Template, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DimensionalPriceGroup`](../../doc/models/dimensional-price-group.md).

## Example Usage

```php
$externalDimensionalPriceGroupId = 'external_dimensional_price_group_id6';

$dimensionalPriceGroupApi = $client->getDimensionalPriceGroupApi();
$apiResponse = $dimensionalPriceGroupApi->fetchDimensionalPriceGroupExternalId($externalDimensionalPriceGroupId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DimensionalPriceGroup:';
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


# Update-Dimensional-Price-Group-External

This endpoint can be used to update the `external_dimensional_price_group_id` and `metadata` of an existing
dimensional price group. Other fields on a dimensional price group are currently immutable.

```php
function updateDimensionalPriceGroupExternal(
    string $externalDimensionalPriceGroupId,
    EditDimensionalPriceGroup $body
): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `externalDimensionalPriceGroupId` | `string` | Template, Required | - |
| `body` | [`EditDimensionalPriceGroup`](../../doc/models/edit-dimensional-price-group.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DimensionalPriceGroup`](../../doc/models/dimensional-price-group.md).

## Example Usage

```php
$externalDimensionalPriceGroupId = 'external_dimensional_price_group_id6';

$body = EditDimensionalPriceGroupBuilder::init()->build();

$dimensionalPriceGroupApi = $client->getDimensionalPriceGroupApi();
$apiResponse = $dimensionalPriceGroupApi->updateDimensionalPriceGroupExternal(
    $externalDimensionalPriceGroupId,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DimensionalPriceGroup:';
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


# Fetch-Dimensional-Price-Group

```php
function fetchDimensionalPriceGroup(string $dimensionalPriceGroupId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `dimensionalPriceGroupId` | `string` | Template, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DimensionalPriceGroup`](../../doc/models/dimensional-price-group.md).

## Example Usage

```php
$dimensionalPriceGroupId = 'dimensional_price_group_id2';

$dimensionalPriceGroupApi = $client->getDimensionalPriceGroupApi();
$apiResponse = $dimensionalPriceGroupApi->fetchDimensionalPriceGroup($dimensionalPriceGroupId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DimensionalPriceGroup:';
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


# Update-Dimensional-Price-Group

This endpoint can be used to update the `external_dimensional_price_group_id` and `metadata` of an existing
dimensional price group. Other fields on a dimensional price group are currently immutable.

```php
function updateDimensionalPriceGroup(
    string $dimensionalPriceGroupId,
    EditDimensionalPriceGroup $body
): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `dimensionalPriceGroupId` | `string` | Template, Required | - |
| `body` | [`EditDimensionalPriceGroup`](../../doc/models/edit-dimensional-price-group.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DimensionalPriceGroup`](../../doc/models/dimensional-price-group.md).

## Example Usage

```php
$dimensionalPriceGroupId = 'dimensional_price_group_id2';

$body = EditDimensionalPriceGroupBuilder::init()->build();

$dimensionalPriceGroupApi = $client->getDimensionalPriceGroupApi();
$apiResponse = $dimensionalPriceGroupApi->updateDimensionalPriceGroup(
    $dimensionalPriceGroupId,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DimensionalPriceGroup:';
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

