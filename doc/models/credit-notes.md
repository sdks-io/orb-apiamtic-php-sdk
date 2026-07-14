
# Credit Notes

*This model accepts additional fields of type array.*

## Structure

`CreditNotes`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`CreditNote[]`](../../doc/models/credit-note.md) | Required | - | getData(): array | setData(array data): void |
| `paginationMetadata` | [`PaginationMetadata`](../../doc/models/pagination-metadata.md) | Required | - | getPaginationMetadata(): PaginationMetadata | setPaginationMetadata(PaginationMetadata paginationMetadata): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CreditNotesBuilder;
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
use ApiReferenceLib\Models\Builders\PaginationMetadataBuilder;

$creditNotes = CreditNotesBuilder::init(
    [
        CreditNoteBuilder::init(
            'id0',
            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
            'credit_note_number4',
            'invoice_id0',
            Type3::REFUND,
            'subtotal6',
            'total0',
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
            ->memo('memo4')
            ->reason(Reason::ENUM_ORDER_CHANGE)
            ->creditNotePdf('credit_note_pdf6')
            ->minimumAmountRefunded('minimum_amount_refunded2')
            ->discounts(
                [
                    null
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
            ->build()
    ],
    PaginationMetadataBuilder::init(
        false
    )
        ->nextCursor('next_cursor2')
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build()
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

