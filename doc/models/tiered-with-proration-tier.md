
# Tiered with Proration Tier

Configuration for a single tiered with proration tier

## Structure

`TieredWithProrationTier`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tierLowerBound` | `string` | Required | Inclusive tier starting value | getTierLowerBound(): string | setTierLowerBound(string tierLowerBound): void |
| `unitAmount` | `string` | Required | Amount per unit | getUnitAmount(): string | setUnitAmount(string unitAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TieredWithProrationTierBuilder;

$tieredWithProrationTier = TieredWithProrationTierBuilder::init(
    'tier_lower_bound2',
    'unit_amount4'
)->build();
```

