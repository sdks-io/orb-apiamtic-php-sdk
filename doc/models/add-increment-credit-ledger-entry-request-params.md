
# Add Increment Credit Ledger Entry Request Params

*This model accepts additional fields of type array.*

## Structure

`AddIncrementCreditLedgerEntryRequestParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `?array<string,string>` | Optional | User-specified key/value pairs for the resource. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): ?array | setMetadata(?array metadata): void |
| `currency` | `?string` | Optional | The currency or custom pricing unit to use for this ledger entry. If this is a real-world currency, it must match the customer's invoicing currency. | getCurrency(): ?string | setCurrency(?string currency): void |
| `description` | `?string` | Optional | Optional metadata that can be specified when adding ledger results via the API. For example, this can be used to note an increment refers to trial credits, or for noting corrections as a result of an incident, etc. | getDescription(): ?string | setDescription(?string description): void |
| `entryType` | `string` | Required, Constant | **Value**: `'increment'` | getEntryType(): string | setEntryType(string entryType): void |
| `amount` | `float` | Required | The number of credits to effect. Note that this is required for increment, decrement, void, or undo operations. | getAmount(): float | setAmount(float amount): void |
| `expiryDate` | DateTime\|null | Optional | This is a container for one-of cases. | getExpiryDate(): ?\DateTime | setExpiryDate(?\DateTime expiryDate): void |
| `effectiveDate` | DateTime\|null | Optional | This is a container for one-of cases. | getEffectiveDate(): ?\DateTime | setEffectiveDate(?\DateTime effectiveDate): void |
| `perUnitCostBasis` | `?string` | Optional | Can only be specified when entry_type=increment. How much, in the customer's currency, a customer paid for a single credit in this block | getPerUnitCostBasis(): ?string | setPerUnitCostBasis(?string perUnitCostBasis): void |
| `invoiceSettings` | [`?IncrementCreditLedgerEntryInvoiceSettings`](../../doc/models/increment-credit-ledger-entry-invoice-settings.md) | Optional | Passing `invoice_settings` automatically generates an invoice for the newly added credits. If `invoice_settings` is passed, you must specify per_unit_cost_basis, as the calculation of the invoice total is done on that basis. | getInvoiceSettings(): ?IncrementCreditLedgerEntryInvoiceSettings | setInvoiceSettings(?IncrementCreditLedgerEntryInvoiceSettings invoiceSettings): void |
| `filters` | [`?(BlockPriceFilter[])`](../../doc/models/block-price-filter.md) | Optional | Optional filter to specify which items this credit block applies to. If not specified, the block will apply to all items for the pricing unit. | getFilters(): ?array | setFilters(?array filters): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AddIncrementCreditLedgerEntryRequestParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$addIncrementCreditLedgerEntryRequestParams = AddIncrementCreditLedgerEntryRequestParamsBuilder::init(
    83.8
)
    ->metadata(
        [
            'key0' => 'metadata1'
        ]
    )
    ->currency('currency8')
    ->description('description8')
    ->expiryDate(
        DateTimeHelper::fromSimpleDateRequired('2016-03-13')
    )
    ->effectiveDate(
        DateTimeHelper::fromSimpleDateRequired('2016-03-13')
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

