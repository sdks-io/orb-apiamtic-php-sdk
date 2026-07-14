
# Create Credit Note Params

## Structure

`CreateCreditNoteParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `lineItems` | [`CreditNoteLineItemParams[]`](../../doc/models/credit-note-line-item-params.md) | Required | **Constraints**: *Minimum Items*: `1` | getLineItems(): array | setLineItems(array lineItems): void |
| `reason` | [`string(Reason1)`](../../doc/models/reason-1.md) | Required | An optional reason for the credit note. | getReason(): string | setReason(string reason): void |
| `memo` | `?string` | Optional | An optional memo to attach to the credit note. | getMemo(): ?string | setMemo(?string memo): void |
| `startDate` | `?DateTime` | Optional | A date string to specify the global credit note service period start date in the customer's timezone. This will be applied to all line items that don't have their own individual service periods specified. If not provided, line items will use their original invoice line item service periods. This date is inclusive. | getStartDate(): ?\DateTime | setStartDate(?\DateTime startDate): void |
| `endDate` | `?DateTime` | Optional | A date string to specify the global credit note service period end date in the customer's timezone. This will be applied to all line items that don't have their own individual service periods specified. If not provided, line items will use their original invoice line item service periods. This date is inclusive. | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CreateCreditNoteParamsBuilder;
use ApiReferenceLib\Models\Builders\CreditNoteLineItemParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Reason1;

$createCreditNoteParams = CreateCreditNoteParamsBuilder::init(
    [
        CreditNoteLineItemParamsBuilder::init(
            '4khy3nwzktxv7',
            'amount0'
        )
            ->startDate(DateTimeHelper::fromSimpleDate('2023-09-22'))
            ->endDate(DateTimeHelper::fromSimpleDate('2023-09-22'))
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    Reason1::DUPLICATE
)
    ->memo('An optional memo for my credit note.')
    ->startDate(DateTimeHelper::fromSimpleDate('2023-09-22'))
    ->endDate(DateTimeHelper::fromSimpleDate('2023-09-22'))
    ->build();
```

