
# Discount Override

*This model accepts additional fields of type array.*

## Structure

`DiscountOverride`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `discountType` | [`string(DiscountType)`](../../doc/models/discount-type.md) | Required | - | getDiscountType(): string | setDiscountType(string discountType): void |
| `percentageDiscount` | `?float` | Optional | Only available if discount_type is `percentage`. This is a number between 0 and 1. | getPercentageDiscount(): ?float | setPercentageDiscount(?float percentageDiscount): void |
| `usageDiscount` | `?float` | Optional | Only available if discount_type is `usage`. Number of usage units that this discount is for | getUsageDiscount(): ?float | setUsageDiscount(?float usageDiscount): void |
| `amountDiscount` | `?string` | Optional | Only available if discount_type is `amount`. | getAmountDiscount(): ?string | setAmountDiscount(?string amountDiscount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\DiscountOverrideBuilder;
use ApiReferenceLib\Models\DiscountType;
use ApiReferenceLib\ApiHelper;

$discountOverride = DiscountOverrideBuilder::init(
    DiscountType::AMOUNT
)
    ->percentageDiscount(0.15)
    ->usageDiscount(51.92)
    ->amountDiscount('amount_discount2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

