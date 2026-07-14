
# Fetch Customer Credit Ledger Query Params

## Structure

`FetchCustomerCreditLedgerQueryParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `limit` | `?int` | Optional | The number of items to fetch. Defaults to 20.<br><br>**Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 500` | getLimit(): ?int | setLimit(?int limit): void |
| `cursor` | `?string` | Optional | Cursor for pagination. This can be populated by the `next_cursor` value returned from the initial request. | getCursor(): ?string | setCursor(?string cursor): void |
| `currency` | `?string` | Optional | The ledger currency or custom pricing unit to use. | getCurrency(): ?string | setCurrency(?string currency): void |
| `minimumAmount` | `?string` | Optional | - | getMinimumAmount(): ?string | setMinimumAmount(?string minimumAmount): void |
| `entryType` | [`?string(EntryType)`](../../doc/models/entry-type.md) | Optional | - | getEntryType(): ?string | setEntryType(?string entryType): void |
| `entryStatus` | [`?string(EntryStatus)`](../../doc/models/entry-status.md) | Optional | - | getEntryStatus(): ?string | setEntryStatus(?string entryStatus): void |
| `createdAtGte` | `?DateTime` | Optional | - | getCreatedAtGte(): ?\DateTime | setCreatedAtGte(?\DateTime createdAtGte): void |
| `createdAtGt` | `?DateTime` | Optional | - | getCreatedAtGt(): ?\DateTime | setCreatedAtGt(?\DateTime createdAtGt): void |
| `createdAtLt` | `?DateTime` | Optional | - | getCreatedAtLt(): ?\DateTime | setCreatedAtLt(?\DateTime createdAtLt): void |
| `createdAtLte` | `?DateTime` | Optional | - | getCreatedAtLte(): ?\DateTime | setCreatedAtLte(?\DateTime createdAtLte): void |

## Example

```php
use ApiReferenceLib\Models\Builders\FetchCustomerCreditLedgerQueryParamsBuilder;
use ApiReferenceLib\Models\EntryType;

$fetchCustomerCreditLedgerQueryParams = FetchCustomerCreditLedgerQueryParamsBuilder::init()
    ->limit(20)
    ->cursor('cursor8')
    ->currency('currency2')
    ->minimumAmount('minimum_amount4')
    ->entryType(EntryType::DECREMENT)
    ->build();
```

