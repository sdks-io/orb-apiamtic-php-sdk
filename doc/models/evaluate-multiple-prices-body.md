
# Evaluate Multiple Prices Body

## Structure

`EvaluateMultiplePricesBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `customerId` | `?string` | Optional | The ID of the customer to which this evaluation is scoped. | getCustomerId(): ?string | setCustomerId(?string customerId): void |
| `externalCustomerId` | `?string` | Optional | The external customer ID of the customer to which this evaluation is scoped. | getExternalCustomerId(): ?string | setExternalCustomerId(?string externalCustomerId): void |
| `timeframeStart` | `DateTime` | Required | The inclusive lower bound for event timestamps | getTimeframeStart(): \DateTime | setTimeframeStart(\DateTime timeframeStart): void |
| `timeframeEnd` | `DateTime` | Required | The exclusive upper bound for event timestamps | getTimeframeEnd(): \DateTime | setTimeframeEnd(\DateTime timeframeEnd): void |
| `priceEvaluations` | [`?(PriceEvaluationRequest[])`](../../doc/models/price-evaluation-request.md) | Optional | List of prices to evaluate (max 100)<br><br>**Constraints**: *Minimum Items*: `1`, *Maximum Items*: `100` | getPriceEvaluations(): ?array | setPriceEvaluations(?array priceEvaluations): void |

## Example

```php
use ApiReferenceLib\Models\Builders\EvaluateMultiplePricesBodyBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\PriceEvaluationRequestBuilder;

$evaluateMultiplePricesBody = EvaluateMultiplePricesBodyBuilder::init(
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->customerId('customer_id6')
    ->externalCustomerId('external_customer_id4')
    ->priceEvaluations(
        [
            null,
            PriceEvaluationRequestBuilder::init()->build()
        ]
    )->build();
```

