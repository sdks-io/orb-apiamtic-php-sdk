
# New Customer Balance Transaction

## Structure

`NewCustomerBalanceTransaction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `amount` | `string` | Required | - | getAmount(): string | setAmount(string amount): void |
| `type` | [`string(Type4)`](../../doc/models/type-4.md) | Required | - | getType(): string | setType(string type): void |
| `description` | `?string` | Optional | An optional description that can be specified around this entry. | getDescription(): ?string | setDescription(?string description): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewCustomerBalanceTransactionBuilder;
use ApiReferenceLib\Models\Type4;

$newCustomerBalanceTransaction = NewCustomerBalanceTransactionBuilder::init(
    'amount2',
    Type4::INCREMENT
)
    ->description('description0')
    ->build();
```

