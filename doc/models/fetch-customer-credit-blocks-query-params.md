
# Fetch Customer Credit Blocks Query Params

## Structure

`FetchCustomerCreditBlocksQueryParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `limit` | `?int` | Optional | The number of items to fetch. Defaults to 20.<br><br>**Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` | getLimit(): ?int | setLimit(?int limit): void |
| `cursor` | `?string` | Optional | Cursor for pagination. This can be populated by the `next_cursor` value returned from the initial request. | getCursor(): ?string | setCursor(?string cursor): void |
| `currency` | `?string` | Optional | The ledger currency or custom pricing unit to use. | getCurrency(): ?string | setCurrency(?string currency): void |
| `includeAllBlocks` | `?bool` | Optional | If set to True, all expired and depleted blocks, as well as active block will be returned.<br><br>**Default**: `false` | getIncludeAllBlocks(): ?bool | setIncludeAllBlocks(?bool includeAllBlocks): void |
| `effectiveDateGte` | `?DateTime` | Optional | - | getEffectiveDateGte(): ?\DateTime | setEffectiveDateGte(?\DateTime effectiveDateGte): void |
| `effectiveDateGt` | `?DateTime` | Optional | - | getEffectiveDateGt(): ?\DateTime | setEffectiveDateGt(?\DateTime effectiveDateGt): void |
| `effectiveDateLt` | `?DateTime` | Optional | - | getEffectiveDateLt(): ?\DateTime | setEffectiveDateLt(?\DateTime effectiveDateLt): void |
| `effectiveDateLte` | `?DateTime` | Optional | - | getEffectiveDateLte(): ?\DateTime | setEffectiveDateLte(?\DateTime effectiveDateLte): void |

## Example

```php
use ApiReferenceLib\Models\Builders\FetchCustomerCreditBlocksQueryParamsBuilder;

$fetchCustomerCreditBlocksQueryParams = FetchCustomerCreditBlocksQueryParamsBuilder::init()
    ->limit(20)
    ->cursor('cursor2')
    ->currency('currency4')
    ->includeAllBlocks(false)
    ->effectiveDateGte(Liquid error: Value cannot be null. (Parameter 'key'))
    ->build();
```

