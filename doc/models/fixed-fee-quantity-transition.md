
# Fixed Fee Quantity Transition

*This model accepts additional fields of type array.*

## Structure

`FixedFeeQuantityTransition`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `priceId` | `string` | Required | - | getPriceId(): string | setPriceId(string priceId): void |
| `effectiveDate` | `DateTime` | Required | - | getEffectiveDate(): \DateTime | setEffectiveDate(\DateTime effectiveDate): void |
| `quantity` | `int` | Required | - | getQuantity(): int | setQuantity(int quantity): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\FixedFeeQuantityTransitionBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$fixedFeeQuantityTransition = FixedFeeQuantityTransitionBuilder::init(
    'price_id6',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    238
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

