# License

```php
$licenseApi = $client->getLicenseApi();
```

## Class Name

`LicenseApi`

## Methods

* [List-Licenses](../../doc/controllers/license.md#list-licenses)
* [Create-License](../../doc/controllers/license.md#create-license)
* [Fetch-License-External-Id](../../doc/controllers/license.md#fetch-license-external-id)
* [Get-License-Usage-by-External-Id](../../doc/controllers/license.md#get-license-usage-by-external-id)
* [Get-License-Usage-by-Type](../../doc/controllers/license.md#get-license-usage-by-type)
* [Fetch-License](../../doc/controllers/license.md#fetch-license)
* [Deactivate-License](../../doc/controllers/license.md#deactivate-license)
* [Get-License-Usage-by-Id](../../doc/controllers/license.md#get-license-usage-by-id)


# List-Licenses

This endpoint returns a list of all licenses for a subscription.

```php
function listLicenses(
    string $subscriptionId,
    ?int $limit = 20,
    ?string $cursor = null,
    ?string $licenseTypeId = null,
    ?string $externalLicenseId = null,
    ?string $status = null
): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `subscriptionId` | `string` | Query, Required | - |
| `limit` | `?int` | Query, Optional | **Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` |
| `cursor` | `?string` | Query, Optional | - |
| `licenseTypeId` | `?string` | Query, Optional | - |
| `externalLicenseId` | `?string` | Query, Optional | - |
| `status` | [`?string(Status7)`](../../doc/models/status-7.md) | Query, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`LicenseApiResources`](../../doc/models/license-api-resources.md).

## Example Usage

```php
$subscriptionId = 'subscription_id0';

$limit = 20;

$licenseApi = $client->getLicenseApi();
$apiResponse = $licenseApi->listLicenses(
    $subscriptionId,
    $limit
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'LicenseApiResources:';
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


# Create-License

This endpoint is used to create a new license for a user.

If a start date is provided, the license will be activated at the **start** of the specified date in the customer's timezone.
Otherwise, the activation time will default to the **start** of the current day in the customer's timezone.

```php
function createLicense(NewLicense $body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`NewLicense`](../../doc/models/new-license.md) | Body, Required | - |

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`LicenseApiResource`](../../doc/models/license-api-resource.md).

## Example Usage

```php
$body = NewLicenseBuilder::init(
    'subscription_id6',
    'license_type_id0',
    'external_license_id2'
)
    ->startDate(DateTimeHelper::fromSimpleDate('2026-01-27'))
    ->endDate(DateTimeHelper::fromSimpleDate('2026-01-27'))
    ->build();

$licenseApi = $client->getLicenseApi();
$apiResponse = $licenseApi->createLicense($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'LicenseApiResource:';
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


# Fetch-License-External-Id

This endpoint is used to fetch a license given an external license identifier.

```php
function fetchLicenseExternalId(
    string $externalLicenseId,
    string $subscriptionId,
    string $licenseTypeId
): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `externalLicenseId` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Query, Required | - |
| `licenseTypeId` | `string` | Query, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`LicenseApiResource`](../../doc/models/license-api-resource.md).

## Example Usage

```php
$externalLicenseId = 'external_license_id8';

$subscriptionId = 'subscription_id0';

$licenseTypeId = 'license_type_id4';

$licenseApi = $client->getLicenseApi();
$apiResponse = $licenseApi->fetchLicenseExternalId(
    $externalLicenseId,
    $subscriptionId,
    $licenseTypeId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'LicenseApiResource:';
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


# Get-License-Usage-by-External-Id

Returns usage and remaining credits for a license identified by its external license ID.

Date range defaults to the current billing period if not specified.

```php
function getLicenseUsageByExternalId(
    string $externalLicenseId,
    string $subscriptionId,
    string $licenseTypeId,
    ?\DateTime $startDate = null,
    ?\DateTime $endDate = null,
    ?string $groupBy = null,
    ?string $cursor = null,
    ?int $limit = 20
): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `externalLicenseId` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Query, Required | - |
| `licenseTypeId` | `string` | Query, Required | - |
| `startDate` | `?DateTime` | Query, Optional | - |
| `endDate` | `?DateTime` | Query, Optional | - |
| `groupBy` | `?string` | Query, Optional | - |
| `cursor` | `?string` | Query, Optional | - |
| `limit` | `?int` | Query, Optional | **Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`LicenseUsages`](../../doc/models/license-usages.md).

## Example Usage

```php
$externalLicenseId = 'external_license_id8';

$subscriptionId = 'subscription_id0';

$licenseTypeId = 'license_type_id4';

$limit = 20;

$licenseApi = $client->getLicenseApi();
$apiResponse = $licenseApi->getLicenseUsageByExternalId(
    $externalLicenseId,
    $subscriptionId,
    $licenseTypeId,
    null,
    null,
    null,
    null,
    $limit
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'LicenseUsages:';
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


# Get-License-Usage-by-Type

Returns usage and remaining credits for all licenses of a given type on a subscription.

Date range defaults to the current billing period if not specified.

```php
function getLicenseUsageByType(
    string $subscriptionId,
    string $licenseTypeId,
    ?\DateTime $startDate = null,
    ?\DateTime $endDate = null,
    ?string $groupBy = null,
    ?string $cursor = null,
    ?int $limit = 20
): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `subscriptionId` | `string` | Query, Required | - |
| `licenseTypeId` | `string` | Query, Required | - |
| `startDate` | `?DateTime` | Query, Optional | - |
| `endDate` | `?DateTime` | Query, Optional | - |
| `groupBy` | `?string` | Query, Optional | - |
| `cursor` | `?string` | Query, Optional | - |
| `limit` | `?int` | Query, Optional | **Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`LicenseUsages`](../../doc/models/license-usages.md).

## Example Usage

```php
$subscriptionId = 'subscription_id0';

$licenseTypeId = 'license_type_id4';

$limit = 20;

$licenseApi = $client->getLicenseApi();
$apiResponse = $licenseApi->getLicenseUsageByType(
    $subscriptionId,
    $licenseTypeId,
    null,
    null,
    null,
    null,
    $limit
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'LicenseUsages:';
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


# Fetch-License

This endpoint is used to fetch a license given an identifier.

```php
function fetchLicense(string $licenseId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `licenseId` | `string` | Template, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`LicenseApiResource`](../../doc/models/license-api-resource.md).

## Example Usage

```php
$licenseId = 'license_id6';

$licenseApi = $client->getLicenseApi();
$apiResponse = $licenseApi->fetchLicense($licenseId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'LicenseApiResource:';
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


# Deactivate-License

This endpoint is used to deactivate an existing license.

If an end date is provided, the license will be deactivated at the **start** of the specified date in the customer's timezone.
Otherwise, the deactivation time will default to the **end** of the current day in the customer's timezone.

```php
function deactivateLicense(string $licenseId, DeactivateLicense $body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `licenseId` | `string` | Template, Required | - |
| `body` | [`DeactivateLicense`](../../doc/models/deactivate-license.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`LicenseApiResource`](../../doc/models/license-api-resource.md).

## Example Usage

```php
$licenseId = 'license_id6';

$body = DeactivateLicenseBuilder::init()
    ->endDate(DateTimeHelper::fromSimpleDate('2026-01-27'))
    ->build();

$licenseApi = $client->getLicenseApi();
$apiResponse = $licenseApi->deactivateLicense(
    $licenseId,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'LicenseApiResource:';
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


# Get-License-Usage-by-Id

Returns usage and remaining credits for a specific license over a date range.

Date range defaults to the current billing period if not specified.

```php
function getLicenseUsageById(
    string $licenseId,
    ?\DateTime $startDate = null,
    ?\DateTime $endDate = null,
    ?string $groupBy = null,
    ?string $cursor = null,
    ?int $limit = 20
): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `licenseId` | `string` | Template, Required | - |
| `startDate` | `?DateTime` | Query, Optional | - |
| `endDate` | `?DateTime` | Query, Optional | - |
| `groupBy` | `?string` | Query, Optional | - |
| `cursor` | `?string` | Query, Optional | - |
| `limit` | `?int` | Query, Optional | **Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`LicenseUsages`](../../doc/models/license-usages.md).

## Example Usage

```php
$licenseId = 'license_id6';

$limit = 20;

$licenseApi = $client->getLicenseApi();
$apiResponse = $licenseApi->getLicenseUsageById(
    $licenseId,
    null,
    null,
    null,
    null,
    $limit
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'LicenseUsages:';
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

