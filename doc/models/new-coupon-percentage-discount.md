
# New Coupon Percentage Discount

*This model accepts additional fields of type array.*

## Structure

`NewCouponPercentageDiscount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `discountType` | `string` | Required, Constant | **Value**: `'percentage'` | getDiscountType(): string | setDiscountType(string discountType): void |
| `percentageDiscount` | `float` | Required | - | getPercentageDiscount(): float | setPercentageDiscount(float percentageDiscount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewCouponPercentageDiscountBuilder;
use ApiReferenceLib\ApiHelper;

$newCouponPercentageDiscount = NewCouponPercentageDiscountBuilder::init(
    42.02
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

