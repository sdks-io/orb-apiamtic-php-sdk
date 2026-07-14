
# Unit with Percent Config

Configuration for unit pricing with percentage

## Structure

`UnitWithPercentConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `unitAmount` | `string` | Required | Rate per unit of usage | getUnitAmount(): string | setUnitAmount(string unitAmount): void |
| `percent` | `string` | Required | What percent, out of 100, of the calculated total to charge | getPercent(): string | setPercent(string percent): void |

## Example

```php
use ApiReferenceLib\Models\Builders\UnitWithPercentConfigBuilder;

$unitWithPercentConfig = UnitWithPercentConfigBuilder::init(
    'unit_amount6',
    'percent4'
)->build();
```

