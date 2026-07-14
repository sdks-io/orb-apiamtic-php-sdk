
# New Coupon Amount Discount

*This model accepts additional fields of type array.*

## Structure

`NewCouponAmountDiscount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `discountType` | `string` | Required, Constant | **Value**: `'amount'` | getDiscountType(): string | setDiscountType(string discountType): void |
| `amountDiscount` | `string` | Required | - | getAmountDiscount(): string | setAmountDiscount(string amountDiscount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewCouponAmountDiscountBuilder;
use ApiReferenceLib\ApiHelper;

$newCouponAmountDiscount = NewCouponAmountDiscountBuilder::init(
    'amount_discount0'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

