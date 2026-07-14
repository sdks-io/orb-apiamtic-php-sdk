
# Percentage Tier

One band of a tiered percentage discount. Bounds are denominated in the discount's currency.
`lower_bound` is the exclusive start of the band and `upper_bound` is the inclusive end;
`upper_bound` is null only for the open-ended final tier.

*This model accepts additional fields of type array.*

## Structure

`PercentageTier`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `lowerBound` | `float` | Required | Exclusive lower bound of cumulative spend for this tier.<br><br>**Constraints**: `>= 0` | getLowerBound(): float | setLowerBound(float lowerBound): void |
| `upperBound` | `?float` | Optional | Inclusive upper bound of cumulative spend for this tier; null for the final open-ended tier. | getUpperBound(): ?float | setUpperBound(?float upperBound): void |
| `percentage` | `float` | Required | The percentage (between 0 and 1) discounted from spend that falls within this tier.<br><br>**Constraints**: `>= 0`, `<= 1` | getPercentage(): float | setPercentage(float percentage): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PercentageTierBuilder;
use ApiReferenceLib\ApiHelper;

$percentageTier = PercentageTierBuilder::init(
    203.5,
    1
)
    ->upperBound(161.56)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

