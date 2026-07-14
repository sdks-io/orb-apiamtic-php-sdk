# Price

The Price resource represents a price that can be billed on a subscription, resulting in a charge on an invoice in
the form of an invoice line item. Prices take a quantity and determine an amount to bill.

Orb supports a few different pricing models out of the box. Each of these models is serialized differently in a
given Price object. The model_type field determines the key for the configuration object that is present.

For more on the types of prices, see [the core concepts documentation](/core-concepts#plan-and-price)

```php
$priceApi = $client->getPriceApi();
```

## Class Name

`PriceApi`

## Methods

* [List-Prices](../../doc/controllers/price.md#list-prices)
* [Create-Price](../../doc/controllers/price.md#create-price)
* [Evaluate-Multiple-Prices](../../doc/controllers/price.md#evaluate-multiple-prices)
* [Evaluate-Preview-Events](../../doc/controllers/price.md#evaluate-preview-events)
* [Fetch-Price-External-Id](../../doc/controllers/price.md#fetch-price-external-id)
* [Update-Price-by-External-Id](../../doc/controllers/price.md#update-price-by-external-id)
* [Fetch-Price](../../doc/controllers/price.md#fetch-price)
* [Update-Price](../../doc/controllers/price.md#update-price)
* [Evaluate-Price](../../doc/controllers/price.md#evaluate-price)


# List-Prices

This endpoint is used to list all add-on prices created using the [price creation endpoint](/api-reference/price/create-price).

```php
function listPrices(?int $limit = 20, ?string $cursor = null): ApiResponse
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Prices`](../../doc/models/prices.md).

## Example Usage

```php
$limit = 20;

$priceApi = $client->getPriceApi();
$apiResponse = $priceApi->listPrices($limit);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Prices:';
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


# Create-Price

This endpoint is used to create a [price](/product-catalog/price-configuration).
A price created using this endpoint is always an add-on, meaning that it's not associated with a specific plan and can instead
be individually added to subscriptions, including subscriptions on different plans.

An `external_price_id` can be optionally specified as an alias to allow ergonomic interaction with prices in the Orb API.

See the [Price resource](/product-catalog/price-configuration) for the specification of
different price model configurations possible in this endpoint.

```php
function createPrice($body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [NewFloatingUnitPrice](../../doc/models/new-floating-unit-price.md)\|[NewFloatingTieredPrice](../../doc/models/new-floating-tiered-price.md)\|[NewFloatingBulkPrice](../../doc/models/new-floating-bulk-price.md)\|[NewFloatingBulkWithFiltersPrice](../../doc/models/new-floating-bulk-with-filters-price.md)\|[NewFloatingPackagePrice](../../doc/models/new-floating-package-price.md)\|[NewFloatingMatrixPrice](../../doc/models/new-floating-matrix-price.md)\|[NewFloatingThresholdTotalAmountPrice](../../doc/models/new-floating-threshold-total-amount-price.md)\|[NewFloatingTieredPackagePrice](../../doc/models/new-floating-tiered-package-price.md)\|[NewFloatingTieredWithMinimumPrice](../../doc/models/new-floating-tiered-with-minimum-price.md)\|[NewFloatingGroupedTieredPrice](../../doc/models/new-floating-grouped-tiered-price.md)\|[NewFloatingTieredPackageWithMinimumPrice](../../doc/models/new-floating-tiered-package-with-minimum-price.md)\|[NewFloatingPackageWithAllocationPrice](../../doc/models/new-floating-package-with-allocation-price.md)\|[NewFloatingUnitWithPercentPrice](../../doc/models/new-floating-unit-with-percent-price.md)\|[NewFloatingMatrixWithAllocationPrice](../../doc/models/new-floating-matrix-with-allocation-price.md)\|[NewFloatingMatrixWithThresholdDiscountsPrice](../../doc/models/new-floating-matrix-with-threshold-discounts-price.md)\|[NewFloatingTieredWithProrationPrice](../../doc/models/new-floating-tiered-with-proration-price.md)\|[NewFloatingUnitWithProrationPrice](../../doc/models/new-floating-unit-with-proration-price.md)\|[NewFloatingGroupedAllocationPrice](../../doc/models/new-floating-grouped-allocation-price.md)\|[NewFloatingBulkWithProrationPrice](../../doc/models/new-floating-bulk-with-proration-price.md)\|[NewFloatingGroupedWithProratedMinimumPrice](../../doc/models/new-floating-grouped-with-prorated-minimum-price.md)\|[NewFloatingGroupedWithMeteredMinimumPrice](../../doc/models/new-floating-grouped-with-metered-minimum-price.md)\|[NewFloatingGroupedWithMinMaxThresholdsPrice](../../doc/models/new-floating-grouped-with-min-max-thresholds-price.md)\|[NewFloatingMatrixWithDisplayNamePrice](../../doc/models/new-floating-matrix-with-display-name-price.md)\|[NewFloatingGroupedTieredPackagePrice](../../doc/models/new-floating-grouped-tiered-package-price.md)\|[NewFloatingMaxGroupTieredPackagePrice](../../doc/models/new-floating-max-group-tiered-package-price.md)\|[NewFloatingScalableMatrixWithUnitPricingPrice](../../doc/models/new-floating-scalable-matrix-with-unit-pricing-price.md)\|[NewFloatingScalableMatrixWithTieredPricingPrice](../../doc/models/new-floating-scalable-matrix-with-tiered-pricing-price.md)\|[NewFloatingCumulativeGroupedBulkPrice](../../doc/models/new-floating-cumulative-grouped-bulk-price.md)\|[NewFloatingCumulativeGroupedAllocationPrice](../../doc/models/new-floating-cumulative-grouped-allocation-price.md)\|[NewFloatingDailyCreditAllowancePrice](../../doc/models/new-floating-daily-credit-allowance-price.md)\|[NewFloatingMeteredAllowancePrice](../../doc/models/new-floating-metered-allowance-price.md)\|[NewFloatingMinimumCompositePrice](../../doc/models/new-floating-minimum-composite-price.md)\|[NewFloatingPercentCompositePrice](../../doc/models/new-floating-percent-composite-price.md)\|[NewFloatingEventOutputPrice](../../doc/models/new-floating-event-output-price.md) | Body, Required | New floating price request body params. |

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `UnitPrice|TieredPrice|BulkPrice|BulkWithFiltersPrice|PackagePrice|MatrixPrice|ThresholdTotalAmountPrice|TieredPackagePrice|TieredWithMinimumPrice|GroupedTieredPrice|TieredPackageWithMinimumPrice|PackageWithAllocationPrice|UnitWithPercentPrice|MatrixWithAllocationPrice|MatrixWithThresholdDiscountsPrice|TieredWithProrationPrice|UnitWithProrationPrice|GroupedAllocationPrice|BulkWithProrationPrice|GroupedWithProratedMinimumPrice|GroupedWithMeteredMinimumPrice|GroupedWithMinMaxThresholdsPrice|MatrixWithDisplayNamePrice|GroupedTieredPackagePrice|MaxGroupTieredPackagePrice|ScalableMatrixWithUnitPricingPrice|ScalableMatrixWithTieredPricingPrice|CumulativeGroupedBulkPrice|CumulativeGroupedAllocationPrice|DailyCreditAllowancePrice|MeteredAllowancePrice|MinimumCompositePrice|PercentCompositePrice|EventOutputPrice`.

## Example Usage

```php
$body = NewFloatingUnitPriceBuilder::init(
    UnitConfigBuilder::init(
        'unit_amount6'
    )
        ->prorated(false)
        ->build(),
    'Annual fee',
    'item_id4',
    Cadence::ONE_TIME,
    'currency4'
)->build();

$priceApi = $client->getPriceApi();
$apiResponse = $priceApi->createPrice($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UnitPrice|TieredPrice|BulkPrice|BulkWithFiltersPrice|PackagePrice|MatrixPrice|ThresholdTotalAmountPrice|TieredPackagePrice|TieredWithMinimumPrice|GroupedTieredPrice|TieredPackageWithMinimumPrice|PackageWithAllocationPrice|UnitWithPercentPrice|MatrixWithAllocationPrice|MatrixWithThresholdDiscountsPrice|TieredWithProrationPrice|UnitWithProrationPrice|GroupedAllocationPrice|BulkWithProrationPrice|GroupedWithProratedMinimumPrice|GroupedWithMeteredMinimumPrice|GroupedWithMinMaxThresholdsPrice|MatrixWithDisplayNamePrice|GroupedTieredPackagePrice|MaxGroupTieredPackagePrice|ScalableMatrixWithUnitPricingPrice|ScalableMatrixWithTieredPricingPrice|CumulativeGroupedBulkPrice|CumulativeGroupedAllocationPrice|DailyCreditAllowancePrice|MeteredAllowancePrice|MinimumCompositePrice|PercentCompositePrice|EventOutputPrice:';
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


# Evaluate-Multiple-Prices

This endpoint is used to evaluate the output of price(s) for a given customer and time range over ingested events.
It enables filtering and grouping the output using
[computed properties](/extensibility/advanced-metrics#computed-properties),
supporting the following workflows:

1. Showing detailed usage and costs to the end customer.
2. Auditing subtotals on invoice line items.

For these workflows, the expressiveness of computed properties in both the filters and grouping is critical.
For example, if you'd like to show your customer their usage grouped by hour and another property, you can
do so with the following `grouping_keys`:
`["hour_floor_timestamp_millis(timestamp_millis)", "my_property"]`.
If you'd like to examine a customer's usage for a specific property value, you can do so with the following `filter`:
`my_property = 'foo' AND my_other_property = 'bar'`.

Prices may either reference existing prices in your Orb account or be defined inline in the request body. Up to
100 prices can be evaluated in a single request.

Prices are evaluated on ingested events and the start of the time range must be no more than 100 days ago. To evaluate
based off a set of provided events, the [evaluate preview events](/api-reference/price/evaluate-preview-events) endpoint
can be used instead.

Note that this is a POST endpoint rather than a GET endpoint because it employs a JSON body rather than query parameters.

```php
function evaluateMultiplePrices(EvaluateMultiplePricesBody $body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`EvaluateMultiplePricesBody`](../../doc/models/evaluate-multiple-prices-body.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`EvaluateMultiplePriceResource`](../../doc/models/evaluate-multiple-price-resource.md).

## Example Usage

```php
$body = EvaluateMultiplePricesBodyBuilder::init(
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)->build();

$priceApi = $client->getPriceApi();
$apiResponse = $priceApi->evaluateMultiplePrices($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'EvaluateMultiplePriceResource:';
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


# Evaluate-Preview-Events

This endpoint evaluates prices on preview events instead of actual usage, making it ideal for building
price calculators and cost estimation tools. You can filter and group results using
[computed properties](/extensibility/advanced-metrics#computed-properties) to analyze
pricing across different dimensions.

Prices may either reference existing prices in your Orb account or be defined inline in the request body. The endpoint has the
following limitations:

1. Up to 100 prices can be evaluated in a single request.
2. Up to 500 preview events can be provided in a single request.

A top-level customer_id is required to evaluate the preview events. Additionally, all events without a customer_id will have
the top-level customer_id added.

Note that this is a POST endpoint rather than a GET endpoint because it employs a JSON body rather than query parameters.

```php
function evaluatePreviewEvents(EvaluateMultiplePricesWithPreviewEventsBody $body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`EvaluateMultiplePricesWithPreviewEventsBody`](../../doc/models/evaluate-multiple-prices-with-preview-events-body.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`EvaluateMultiplePriceResource`](../../doc/models/evaluate-multiple-price-resource.md).

## Example Usage

```php
$body = EvaluateMultiplePricesWithPreviewEventsBodyBuilder::init(
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)->build();

$priceApi = $client->getPriceApi();
$apiResponse = $priceApi->evaluatePreviewEvents($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'EvaluateMultiplePriceResource:';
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


# Fetch-Price-External-Id

This endpoint returns a price given an external price id.
See the [price creation API](/api-reference/price/create-price) for more information about external price aliases.

```php
function fetchPriceExternalId(string $externalPriceId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `externalPriceId` | `string` | Template, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `UnitPrice|TieredPrice|BulkPrice|BulkWithFiltersPrice|PackagePrice|MatrixPrice|ThresholdTotalAmountPrice|TieredPackagePrice|TieredWithMinimumPrice|GroupedTieredPrice|TieredPackageWithMinimumPrice|PackageWithAllocationPrice|UnitWithPercentPrice|MatrixWithAllocationPrice|MatrixWithThresholdDiscountsPrice|TieredWithProrationPrice|UnitWithProrationPrice|GroupedAllocationPrice|BulkWithProrationPrice|GroupedWithProratedMinimumPrice|GroupedWithMeteredMinimumPrice|GroupedWithMinMaxThresholdsPrice|MatrixWithDisplayNamePrice|GroupedTieredPackagePrice|MaxGroupTieredPackagePrice|ScalableMatrixWithUnitPricingPrice|ScalableMatrixWithTieredPricingPrice|CumulativeGroupedBulkPrice|CumulativeGroupedAllocationPrice|DailyCreditAllowancePrice|MeteredAllowancePrice|MinimumCompositePrice|PercentCompositePrice|EventOutputPrice`.

## Example Usage

```php
$externalPriceId = 'external_price_id4';

$priceApi = $client->getPriceApi();
$apiResponse = $priceApi->fetchPriceExternalId($externalPriceId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UnitPrice|TieredPrice|BulkPrice|BulkWithFiltersPrice|PackagePrice|MatrixPrice|ThresholdTotalAmountPrice|TieredPackagePrice|TieredWithMinimumPrice|GroupedTieredPrice|TieredPackageWithMinimumPrice|PackageWithAllocationPrice|UnitWithPercentPrice|MatrixWithAllocationPrice|MatrixWithThresholdDiscountsPrice|TieredWithProrationPrice|UnitWithProrationPrice|GroupedAllocationPrice|BulkWithProrationPrice|GroupedWithProratedMinimumPrice|GroupedWithMeteredMinimumPrice|GroupedWithMinMaxThresholdsPrice|MatrixWithDisplayNamePrice|GroupedTieredPackagePrice|MaxGroupTieredPackagePrice|ScalableMatrixWithUnitPricingPrice|ScalableMatrixWithTieredPricingPrice|CumulativeGroupedBulkPrice|CumulativeGroupedAllocationPrice|DailyCreditAllowancePrice|MeteredAllowancePrice|MinimumCompositePrice|PercentCompositePrice|EventOutputPrice:';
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


# Update-Price-by-External-Id

This endpoint allows you to update the `metadata` property on a price. If you pass null for the metadata value,
it will clear any existing metadata for that price.

```php
function updatePriceByExternalId(string $externalPriceId, UpdatePriceRequestParams $body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `externalPriceId` | `string` | Template, Required | - |
| `body` | [`UpdatePriceRequestParams`](../../doc/models/update-price-request-params.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `UnitPrice|TieredPrice|BulkPrice|BulkWithFiltersPrice|PackagePrice|MatrixPrice|ThresholdTotalAmountPrice|TieredPackagePrice|TieredWithMinimumPrice|GroupedTieredPrice|TieredPackageWithMinimumPrice|PackageWithAllocationPrice|UnitWithPercentPrice|MatrixWithAllocationPrice|MatrixWithThresholdDiscountsPrice|TieredWithProrationPrice|UnitWithProrationPrice|GroupedAllocationPrice|BulkWithProrationPrice|GroupedWithProratedMinimumPrice|GroupedWithMeteredMinimumPrice|GroupedWithMinMaxThresholdsPrice|MatrixWithDisplayNamePrice|GroupedTieredPackagePrice|MaxGroupTieredPackagePrice|ScalableMatrixWithUnitPricingPrice|ScalableMatrixWithTieredPricingPrice|CumulativeGroupedBulkPrice|CumulativeGroupedAllocationPrice|DailyCreditAllowancePrice|MeteredAllowancePrice|MinimumCompositePrice|PercentCompositePrice|EventOutputPrice`.

## Example Usage

```php
$externalPriceId = 'external_price_id4';

$body = UpdatePriceRequestParamsBuilder::init()->build();

$priceApi = $client->getPriceApi();
$apiResponse = $priceApi->updatePriceByExternalId(
    $externalPriceId,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UnitPrice|TieredPrice|BulkPrice|BulkWithFiltersPrice|PackagePrice|MatrixPrice|ThresholdTotalAmountPrice|TieredPackagePrice|TieredWithMinimumPrice|GroupedTieredPrice|TieredPackageWithMinimumPrice|PackageWithAllocationPrice|UnitWithPercentPrice|MatrixWithAllocationPrice|MatrixWithThresholdDiscountsPrice|TieredWithProrationPrice|UnitWithProrationPrice|GroupedAllocationPrice|BulkWithProrationPrice|GroupedWithProratedMinimumPrice|GroupedWithMeteredMinimumPrice|GroupedWithMinMaxThresholdsPrice|MatrixWithDisplayNamePrice|GroupedTieredPackagePrice|MaxGroupTieredPackagePrice|ScalableMatrixWithUnitPricingPrice|ScalableMatrixWithTieredPricingPrice|CumulativeGroupedBulkPrice|CumulativeGroupedAllocationPrice|DailyCreditAllowancePrice|MeteredAllowancePrice|MinimumCompositePrice|PercentCompositePrice|EventOutputPrice:';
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


# Fetch-Price

This endpoint returns a price given an identifier.

```php
function fetchPrice(string $priceId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `priceId` | `string` | Template, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `UnitPrice|TieredPrice|BulkPrice|BulkWithFiltersPrice|PackagePrice|MatrixPrice|ThresholdTotalAmountPrice|TieredPackagePrice|TieredWithMinimumPrice|GroupedTieredPrice|TieredPackageWithMinimumPrice|PackageWithAllocationPrice|UnitWithPercentPrice|MatrixWithAllocationPrice|MatrixWithThresholdDiscountsPrice|TieredWithProrationPrice|UnitWithProrationPrice|GroupedAllocationPrice|BulkWithProrationPrice|GroupedWithProratedMinimumPrice|GroupedWithMeteredMinimumPrice|GroupedWithMinMaxThresholdsPrice|MatrixWithDisplayNamePrice|GroupedTieredPackagePrice|MaxGroupTieredPackagePrice|ScalableMatrixWithUnitPricingPrice|ScalableMatrixWithTieredPricingPrice|CumulativeGroupedBulkPrice|CumulativeGroupedAllocationPrice|DailyCreditAllowancePrice|MeteredAllowancePrice|MinimumCompositePrice|PercentCompositePrice|EventOutputPrice`.

## Example Usage

```php
$priceId = 'price_id6';

$priceApi = $client->getPriceApi();
$apiResponse = $priceApi->fetchPrice($priceId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UnitPrice|TieredPrice|BulkPrice|BulkWithFiltersPrice|PackagePrice|MatrixPrice|ThresholdTotalAmountPrice|TieredPackagePrice|TieredWithMinimumPrice|GroupedTieredPrice|TieredPackageWithMinimumPrice|PackageWithAllocationPrice|UnitWithPercentPrice|MatrixWithAllocationPrice|MatrixWithThresholdDiscountsPrice|TieredWithProrationPrice|UnitWithProrationPrice|GroupedAllocationPrice|BulkWithProrationPrice|GroupedWithProratedMinimumPrice|GroupedWithMeteredMinimumPrice|GroupedWithMinMaxThresholdsPrice|MatrixWithDisplayNamePrice|GroupedTieredPackagePrice|MaxGroupTieredPackagePrice|ScalableMatrixWithUnitPricingPrice|ScalableMatrixWithTieredPricingPrice|CumulativeGroupedBulkPrice|CumulativeGroupedAllocationPrice|DailyCreditAllowancePrice|MeteredAllowancePrice|MinimumCompositePrice|PercentCompositePrice|EventOutputPrice:';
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


# Update-Price

This endpoint allows you to update the `metadata` property on a price. If you pass null for the metadata value,
it will clear any existing metadata for that price.

```php
function updatePrice(string $priceId, UpdatePriceRequestParams $body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `priceId` | `string` | Template, Required | - |
| `body` | [`UpdatePriceRequestParams`](../../doc/models/update-price-request-params.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `UnitPrice|TieredPrice|BulkPrice|BulkWithFiltersPrice|PackagePrice|MatrixPrice|ThresholdTotalAmountPrice|TieredPackagePrice|TieredWithMinimumPrice|GroupedTieredPrice|TieredPackageWithMinimumPrice|PackageWithAllocationPrice|UnitWithPercentPrice|MatrixWithAllocationPrice|MatrixWithThresholdDiscountsPrice|TieredWithProrationPrice|UnitWithProrationPrice|GroupedAllocationPrice|BulkWithProrationPrice|GroupedWithProratedMinimumPrice|GroupedWithMeteredMinimumPrice|GroupedWithMinMaxThresholdsPrice|MatrixWithDisplayNamePrice|GroupedTieredPackagePrice|MaxGroupTieredPackagePrice|ScalableMatrixWithUnitPricingPrice|ScalableMatrixWithTieredPricingPrice|CumulativeGroupedBulkPrice|CumulativeGroupedAllocationPrice|DailyCreditAllowancePrice|MeteredAllowancePrice|MinimumCompositePrice|PercentCompositePrice|EventOutputPrice`.

## Example Usage

```php
$priceId = 'price_id6';

$body = UpdatePriceRequestParamsBuilder::init()->build();

$priceApi = $client->getPriceApi();
$apiResponse = $priceApi->updatePrice(
    $priceId,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UnitPrice|TieredPrice|BulkPrice|BulkWithFiltersPrice|PackagePrice|MatrixPrice|ThresholdTotalAmountPrice|TieredPackagePrice|TieredWithMinimumPrice|GroupedTieredPrice|TieredPackageWithMinimumPrice|PackageWithAllocationPrice|UnitWithPercentPrice|MatrixWithAllocationPrice|MatrixWithThresholdDiscountsPrice|TieredWithProrationPrice|UnitWithProrationPrice|GroupedAllocationPrice|BulkWithProrationPrice|GroupedWithProratedMinimumPrice|GroupedWithMeteredMinimumPrice|GroupedWithMinMaxThresholdsPrice|MatrixWithDisplayNamePrice|GroupedTieredPackagePrice|MaxGroupTieredPackagePrice|ScalableMatrixWithUnitPricingPrice|ScalableMatrixWithTieredPricingPrice|CumulativeGroupedBulkPrice|CumulativeGroupedAllocationPrice|DailyCreditAllowancePrice|MeteredAllowancePrice|MinimumCompositePrice|PercentCompositePrice|EventOutputPrice:';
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


# Evaluate-Price

[NOTE] It is recommended to use the `/v1/prices/evaluate` which offers further functionality, such as multiple prices, inline
price definitions, and querying over preview events.

This endpoint is used to evaluate the output of a price for a given customer and time range.
It enables filtering and grouping the output using
[computed properties](/extensibility/advanced-metrics#computed-properties),
supporting the following workflows:

1. Showing detailed usage and costs to the end customer.
2. Auditing subtotals on invoice line items.

For these workflows, the expressiveness of computed properties in both the filters and grouping is critical.
For example, if you'd like to show your customer their usage grouped by hour and another property, you can
do so with the following `grouping_keys`:
`["hour_floor_timestamp_millis(timestamp_millis)", "my_property"]`.
If you'd like to examine a customer's usage for a specific property value, you can do so with the following `filter`:
`my_property = 'foo' AND my_other_property = 'bar'`.

By default, the start of the time range must be no more than 100 days ago and the length of the results
must be no greater than 1000. Note that this is a POST endpoint rather than a GET endpoint because it
employs a JSON body rather than query parameters.

```php
function evaluatePrice(string $priceId, EvaluatePriceBody $body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `priceId` | `string` | Template, Required | - |
| `body` | [`EvaluatePriceBody`](../../doc/models/evaluate-price-body.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`EvaluatePriceResource`](../../doc/models/evaluate-price-resource.md).

## Example Usage

```php
$priceId = 'price_id6';

$body = EvaluatePriceBodyBuilder::init(
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->filter('my_numeric_property > 100 AND my_other_property = \'bar\'')
    ->groupingKeys(
        [
            'case when my_event_type = \'foo\' then true else false end'
        ]
    )
    ->build();

$priceApi = $client->getPriceApi();
$apiResponse = $priceApi->evaluatePrice(
    $priceId,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'EvaluatePriceResource:';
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

