
# Unit Config

Configuration for unit pricing

## Structure

`UnitConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `unitAmount` | `string` | Required | Rate per unit of usage | getUnitAmount(): string | setUnitAmount(string unitAmount): void |
| `prorated` | `?bool` | Optional | If true, subtotals from this price are prorated based on the service period<br><br>**Default**: `false` | getProrated(): ?bool | setProrated(?bool prorated): void |

## Example

```php
use ApiReferenceLib\Models\Builders\UnitConfigBuilder;

$unitConfig = UnitConfigBuilder::init(
    'unit_amount2'
)
    ->prorated(false)
    ->build();
```

