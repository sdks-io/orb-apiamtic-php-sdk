
# Credit Note Line Item Discount

*This model accepts additional fields of type array.*

## Structure

`CreditNoteLineItemDiscount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `discountType` | [`string(DiscountType1)`](../../doc/models/discount-type-1.md) | Required | - | getDiscountType(): string | setDiscountType(string discountType): void |
| `percentageDiscount` | `float` | Required | - | getPercentageDiscount(): float | setPercentageDiscount(float percentageDiscount): void |
| `amountDiscount` | `?string` | Optional | - | getAmountDiscount(): ?string | setAmountDiscount(?string amountDiscount): void |
| `amountApplied` | `string` | Required | - | getAmountApplied(): string | setAmountApplied(string amountApplied): void |
| `reason` | `?string` | Optional | - | getReason(): ?string | setReason(?string reason): void |
| `appliesToPriceIds` | `string[]` | Required | - | getAppliesToPriceIds(): array | setAppliesToPriceIds(array appliesToPriceIds): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CreditNoteLineItemDiscountBuilder;
use ApiReferenceLib\Models\DiscountType1;
use ApiReferenceLib\ApiHelper;

$creditNoteLineItemDiscount = CreditNoteLineItemDiscountBuilder::init(
    'id8',
    DiscountType1::PERCENTAGE,
    23.7,
    'amount_applied4',
    [
        'applies_to_price_ids6',
        'applies_to_price_ids7'
    ]
)
    ->amountDiscount('amount_discount2')
    ->reason('reason4')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

