
# Percentage Discount Creation Params

*This model accepts additional fields of type array.*

## Structure

`PercentageDiscountCreationParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `discountType` | `string` | Required, Constant | **Value**: `'percentage'` | getDiscountType(): string | setDiscountType(string discountType): void |
| `percentageDiscount` | `float` | Required | Only available if discount_type is `percentage`. This is a number between 0 and 1. | getPercentageDiscount(): float | setPercentageDiscount(float percentageDiscount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PercentageDiscountCreationParamsBuilder;
use ApiReferenceLib\ApiHelper;

$percentageDiscountCreationParams = PercentageDiscountCreationParamsBuilder::init(
    0.15
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

