
# Credit Note Line Item

*This model accepts additional fields of type array.*

## Structure

`CreditNoteLineItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | The Orb id of this resource. | getId(): string | setId(string id): void |
| `name` | `string` | Required | The name of the corresponding invoice line item. | getName(): string | setName(string name): void |
| `subtotal` | `string` | Required | The amount of the line item, excluding any line item minimums and discounts. | getSubtotal(): string | setSubtotal(string subtotal): void |
| `amount` | `string` | Required | The amount of the line item, including any line item minimums and discounts. | getAmount(): string | setAmount(string amount): void |
| `quantity` | `?float` | Required | An optional quantity credited. | getQuantity(): ?float | setQuantity(?float quantity): void |
| `discounts` | [`?(CreditNoteLineItemDiscount[])`](../../doc/models/credit-note-line-item-discount.md) | Optional | Any line item discounts from the invoice's line item. | getDiscounts(): ?array | setDiscounts(?array discounts): void |
| `taxAmounts` | [`TaxAmount[]`](../../doc/models/tax-amount.md) | Required | Any tax amounts applied onto the line item. | getTaxAmounts(): array | setTaxAmounts(array taxAmounts): void |
| `itemId` | `string` | Required | The id of the item associated with this line item. | getItemId(): string | setItemId(string itemId): void |
| `startTimeInclusive` | `?DateTime` | Optional | The start time of the service period for this credit note line item. | getStartTimeInclusive(): ?\DateTime | setStartTimeInclusive(?\DateTime startTimeInclusive): void |
| `endTimeExclusive` | `?DateTime` | Optional | The end time of the service period for this credit note line item. | getEndTimeExclusive(): ?\DateTime | setEndTimeExclusive(?\DateTime endTimeExclusive): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CreditNoteLineItemBuilder;
use ApiReferenceLib\Models\Builders\TaxAmountBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\CreditNoteLineItemDiscountBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;

$creditNoteLineItem = CreditNoteLineItemBuilder::init(
    'id0',
    'name0',
    'subtotal6',
    'amount2',
    [
        TaxAmountBuilder::init(
            'tax_rate_description4',
            'amount8'
        )
            ->taxRatePercentage('tax_rate_percentage0')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    'item_id0'
)
    ->quantity(178.06)
    ->discounts(
        [
            null,
            CreditNoteLineItemDiscountBuilder::init(
                '',
                '',
                0.0,
                '',
                []
            )->build()
        ]
    )
    ->startTimeInclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->endTimeExclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

