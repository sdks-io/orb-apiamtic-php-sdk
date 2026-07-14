
# Unit with Proration Config

Configuration for unit pricing with proration

## Structure

`UnitWithProrationConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `unitAmount` | `string` | Required | Rate per unit of usage | getUnitAmount(): string | setUnitAmount(string unitAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\UnitWithProrationConfigBuilder;

$unitWithProrationConfig = UnitWithProrationConfigBuilder::init(
    'unit_amount0'
)->build();
```

