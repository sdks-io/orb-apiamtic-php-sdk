
# Credit Note Line Item Params

*This model accepts additional fields of type array.*

## Structure

`CreditNoteLineItemParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `invoiceLineItemId` | `string` | Required | The ID of the line item to credit. | getInvoiceLineItemId(): string | setInvoiceLineItemId(string invoiceLineItemId): void |
| `amount` | `string` | Required | The total amount in the invoice's currency to credit this line item. | getAmount(): string | setAmount(string amount): void |
| `startDate` | `?DateTime` | Optional | A date string to specify this line item's credit note service period start date in the customer's timezone. If provided, this will be used for this specific line item. If not provided, will use the global start_date if available, otherwise defaults to the original invoice line item's start date. This date is inclusive. | getStartDate(): ?\DateTime | setStartDate(?\DateTime startDate): void |
| `endDate` | `?DateTime` | Optional | A date string to specify this line item's credit note service period end date in the customer's timezone. If provided, this will be used for this specific line item. If not provided, will use the global end_date if available, otherwise defaults to the original invoice line item's end date. This date is inclusive. | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CreditNoteLineItemParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$creditNoteLineItemParams = CreditNoteLineItemParamsBuilder::init(
    '4khy3nwzktxv7',
    'amount8'
)
    ->startDate(DateTimeHelper::fromSimpleDate('2023-09-22'))
    ->endDate(DateTimeHelper::fromSimpleDate('2023-09-22'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

