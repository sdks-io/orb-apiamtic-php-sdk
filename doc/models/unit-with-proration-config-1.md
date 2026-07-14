
# Unit with Proration Config 1

Configuration for unit_with_proration pricing

## Structure

`UnitWithProrationConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `unitAmount` | `string` | Required | Rate per unit of usage | getUnitAmount(): string | setUnitAmount(string unitAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\UnitWithProrationConfig1Builder;

$unitWithProrationConfig1 = UnitWithProrationConfig1Builder::init(
    'unit_amount8'
)->build();
```

