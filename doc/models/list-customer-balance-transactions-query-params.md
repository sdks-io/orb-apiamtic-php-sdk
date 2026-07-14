
# List Customer Balance Transactions Query Params

## Structure

`ListCustomerBalanceTransactionsQueryParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `limit` | `?int` | Optional | The number of items to fetch. Defaults to 20.<br><br>**Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` | getLimit(): ?int | setLimit(?int limit): void |
| `cursor` | `?string` | Optional | Cursor for pagination. This can be populated by the `next_cursor` value returned from the initial request. | getCursor(): ?string | setCursor(?string cursor): void |
| `operationTimeGte` | `?DateTime` | Optional | - | getOperationTimeGte(): ?\DateTime | setOperationTimeGte(?\DateTime operationTimeGte): void |
| `operationTimeGt` | `?DateTime` | Optional | - | getOperationTimeGt(): ?\DateTime | setOperationTimeGt(?\DateTime operationTimeGt): void |
| `operationTimeLt` | `?DateTime` | Optional | - | getOperationTimeLt(): ?\DateTime | setOperationTimeLt(?\DateTime operationTimeLt): void |
| `operationTimeLte` | `?DateTime` | Optional | - | getOperationTimeLte(): ?\DateTime | setOperationTimeLte(?\DateTime operationTimeLte): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ListCustomerBalanceTransactionsQueryParamsBuilder;

$listCustomerBalanceTransactionsQueryParams = ListCustomerBalanceTransactionsQueryParamsBuilder::init()
    ->limit(20)
    ->cursor('cursor2')
    ->operationTimeGte(Liquid error: Value cannot be null. (Parameter 'key'))
    ->operationTimeGt(Liquid error: Value cannot be null. (Parameter 'key'))
    ->operationTimeLt(Liquid error: Value cannot be null. (Parameter 'key'))
    ->build();
```

