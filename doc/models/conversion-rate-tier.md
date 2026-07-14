
# Conversion Rate Tier

## Structure

`ConversionRateTier`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `firstUnit` | `float` | Required | Exclusive tier starting value | getFirstUnit(): float | setFirstUnit(float firstUnit): void |
| `lastUnit` | `?float` | Optional | Inclusive tier ending value. If null, this is treated as the last tier | getLastUnit(): ?float | setLastUnit(?float lastUnit): void |
| `unitAmount` | `string` | Required | Amount per unit of overage | getUnitAmount(): string | setUnitAmount(string unitAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ConversionRateTierBuilder;

$conversionRateTier = ConversionRateTierBuilder::init(
    168.02,
    'unit_amount4'
)
    ->lastUnit(235.34)
    ->build();
```

