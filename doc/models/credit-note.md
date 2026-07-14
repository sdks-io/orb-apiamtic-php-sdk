
# Credit Note

The [Credit Note](/invoicing/credit-notes) resource represents a credit that has been applied to a
particular invoice.

*This model accepts additional fields of type array.*

## Structure

`CreditNote`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | The Orb id of this credit note. | getId(): string | setId(string id): void |
| `createdAt` | `DateTime` | Required | The creation time of the resource in Orb. | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `voidedAt` | `?DateTime` | Required | The time at which the credit note was voided in Orb, if applicable. | getVoidedAt(): ?\DateTime | setVoidedAt(?\DateTime voidedAt): void |
| `creditNoteNumber` | `string` | Required | The unique identifier for credit notes. | getCreditNoteNumber(): string | setCreditNoteNumber(string creditNoteNumber): void |
| `invoiceId` | `string` | Required | The id of the invoice resource that this credit note is applied to. | getInvoiceId(): string | setInvoiceId(string invoiceId): void |
| `memo` | `?string` | Required | An optional memo supplied on the credit note. | getMemo(): ?string | setMemo(?string memo): void |
| `reason` | [`?string(Reason)`](../../doc/models/reason.md) | Required | - | getReason(): ?string | setReason(?string reason): void |
| `type` | [`string(Type3)`](../../doc/models/type-3.md) | Required | - | getType(): string | setType(string type): void |
| `subtotal` | `string` | Required | The total prior to any creditable invoice-level discounts or minimums. | getSubtotal(): string | setSubtotal(string subtotal): void |
| `total` | `string` | Required | The total including creditable invoice-level discounts or minimums, and tax. | getTotal(): string | setTotal(string total): void |
| `customer` | [`CustomerMinified`](../../doc/models/customer-minified.md) | Required | - | getCustomer(): CustomerMinified | setCustomer(CustomerMinified customer): void |
| `creditNotePdf` | `?string` | Required | A URL to a PDF of the credit note. | getCreditNotePdf(): ?string | setCreditNotePdf(?string creditNotePdf): void |
| `minimumAmountRefunded` | `?string` | Required | Any credited amount from the applied minimum on the invoice. | getMinimumAmountRefunded(): ?string | setMinimumAmountRefunded(?string minimumAmountRefunded): void |
| `discounts` | [`?(CreditNoteDiscount[])`](../../doc/models/credit-note-discount.md) | Optional | Any discounts applied on the original invoice. | getDiscounts(): ?array | setDiscounts(?array discounts): void |
| `maximumAmountAdjustment` | [`?CreditNoteDiscount`](../../doc/models/credit-note-discount.md) | Required | The maximum amount applied on the original invoice | getMaximumAmountAdjustment(): ?CreditNoteDiscount | setMaximumAmountAdjustment(?CreditNoteDiscount maximumAmountAdjustment): void |
| `lineItems` | [`CreditNoteLineItem[]`](../../doc/models/credit-note-line-item.md) | Required | All of the line items associated with this credit note. | getLineItems(): array | setLineItems(array lineItems): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CreditNoteBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Type3;
use ApiReferenceLib\Models\Builders\CustomerMinifiedBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\CreditNoteLineItemBuilder;
use ApiReferenceLib\Models\Builders\TaxAmountBuilder;
use ApiReferenceLib\Models\Builders\CreditNoteLineItemDiscountBuilder;
use ApiReferenceLib\Models\Reason;
use ApiReferenceLib\Models\Builders\CreditNoteDiscountBuilder;
use ApiReferenceLib\Models\Builders\CreditNoteDiscountAppliesToPriceBuilder;

$creditNote = CreditNoteBuilder::init(
    'id6',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    'credit_note_number0',
    'invoice_id6',
    Type3::REFUND,
    'subtotal0',
    'total6',
    CustomerMinifiedBuilder::init(
        'id0'
    )
        ->externalCustomerId('external_customer_id6')
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    [
        CreditNoteLineItemBuilder::init(
            'id8',
            'name8',
            'subtotal8',
            'amount0',
            [
                TaxAmountBuilder::init(
                    'tax_rate_description4',
                    'amount8'
                )
                    ->taxRatePercentage('tax_rate_percentage0')
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            ],
            'item_id8'
        )
            ->quantity(70.14)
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
            ->build()
    ]
)
    ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->memo('memo0')
    ->reason(Reason::ENUM_ORDER_CHANGE)
    ->creditNotePdf('credit_note_pdf2')
    ->minimumAmountRefunded('minimum_amount_refunded8')
    ->discounts(
        [
            null,
            CreditNoteDiscountBuilder::init(
                0.0,
                ''
            )->build()
        ]
    )
    ->maximumAmountAdjustment(
        CreditNoteDiscountBuilder::init(
            144.34,
            'amount_applied8'
        )
            ->reason('reason2')
            ->appliesToPrices(
                [
                    CreditNoteDiscountAppliesToPriceBuilder::init(
                        'id6',
                        'name6'
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

