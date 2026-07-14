
# Conversion Rate Unit Config

## Structure

`ConversionRateUnitConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `unitAmount` | `string` | Required | Amount per unit of overage | getUnitAmount(): string | setUnitAmount(string unitAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ConversionRateUnitConfigBuilder;

$conversionRateUnitConfig = ConversionRateUnitConfigBuilder::init(
    'unit_amount4'
)->build();
```

