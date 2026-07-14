
# New Tiered Percentage Discount Tier

*This model accepts additional fields of type array.*

## Structure

`NewTieredPercentageDiscountTier`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `lowerBound` | `float` | Required | Exclusive lower bound of cumulative spend for this tier.<br><br>**Constraints**: `>= 0` | getLowerBound(): float | setLowerBound(float lowerBound): void |
| `upperBound` | `?float` | Optional | Inclusive upper bound of cumulative spend; null for the final open-ended tier. | getUpperBound(): ?float | setUpperBound(?float upperBound): void |
| `percentage` | `float` | Required | The percentage (0-1) discounted from spend in this tier. | getPercentage(): float | setPercentage(float percentage): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewTieredPercentageDiscountTierBuilder;
use ApiReferenceLib\ApiHelper;

$newTieredPercentageDiscountTier = NewTieredPercentageDiscountTierBuilder::init(
    216.06,
    153.46
)
    ->upperBound(174.12)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

