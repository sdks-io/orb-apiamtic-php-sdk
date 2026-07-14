
# Price Interval Fixed Fee Quantity Transition Params

*This model accepts additional fields of type array.*

## Structure

`PriceIntervalFixedFeeQuantityTransitionParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `quantity` | `int` | Required | The quantity of the fixed fee quantity transition. | getQuantity(): int | setQuantity(int quantity): void |
| `effectiveDate` | DateTime | Required | This is a container for one-of cases. | getEffectiveDate(): \DateTime | setEffectiveDate(\DateTime effectiveDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PriceIntervalFixedFeeQuantityTransitionParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$priceIntervalFixedFeeQuantityTransitionParams = PriceIntervalFixedFeeQuantityTransitionParamsBuilder::init(
    5,
    DateTimeHelper::fromSimpleDateRequired('2023-05-01')
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

