
# Tier

Configuration for a single tier

## Structure

`Tier`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `firstUnit` | `float` | Required | Exclusive tier starting value | getFirstUnit(): float | setFirstUnit(float firstUnit): void |
| `lastUnit` | `?float` | Optional | Inclusive tier ending value. This value is null if and only if this is the last tier. | getLastUnit(): ?float | setLastUnit(?float lastUnit): void |
| `unitAmount` | `string` | Required | Amount per unit | getUnitAmount(): string | setUnitAmount(string unitAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TierBuilder;

$tier = TierBuilder::init(
    106.86,
    'unit_amount8'
)
    ->lastUnit(81.82)
    ->build();
```

