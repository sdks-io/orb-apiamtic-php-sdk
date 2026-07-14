
# Unit with Percent Config 1

Configuration for unit_with_percent pricing

## Structure

`UnitWithPercentConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `unitAmount` | `string` | Required | Rate per unit of usage | getUnitAmount(): string | setUnitAmount(string unitAmount): void |
| `percent` | `string` | Required | What percent, out of 100, of the calculated total to charge | getPercent(): string | setPercent(string percent): void |

## Example

```php
use ApiReferenceLib\Models\Builders\UnitWithPercentConfig1Builder;

$unitWithPercentConfig1 = UnitWithPercentConfig1Builder::init(
    'unit_amount0',
    'percent8'
)->build();
```

