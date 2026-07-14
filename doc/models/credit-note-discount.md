
# Credit Note Discount

*This model accepts additional fields of type array.*

## Structure

`CreditNoteDiscount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `discountType` | `string` | Required, Constant | **Value**: `'percentage'` | getDiscountType(): string | setDiscountType(string discountType): void |
| `percentageDiscount` | `float` | Required | - | getPercentageDiscount(): float | setPercentageDiscount(float percentageDiscount): void |
| `amountApplied` | `string` | Required | - | getAmountApplied(): string | setAmountApplied(string amountApplied): void |
| `reason` | `?string` | Optional | - | getReason(): ?string | setReason(?string reason): void |
| `appliesToPrices` | [`?(CreditNoteDiscountAppliesToPrice[])`](../../doc/models/credit-note-discount-applies-to-price.md) | Optional | - | getAppliesToPrices(): ?array | setAppliesToPrices(?array appliesToPrices): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CreditNoteDiscountBuilder;
use ApiReferenceLib\Models\Builders\CreditNoteDiscountAppliesToPriceBuilder;
use ApiReferenceLib\ApiHelper;

$creditNoteDiscount = CreditNoteDiscountBuilder::init(
    113.46,
    'amount_applied0'
)
    ->reason('reason0')
    ->appliesToPrices(
        [
            CreditNoteDiscountAppliesToPriceBuilder::init(
                'id6',
                'name6'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            CreditNoteDiscountAppliesToPriceBuilder::init(
                'id6',
                'name6'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            CreditNoteDiscountAppliesToPriceBuilder::init(
                'id6',
                'name6'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

