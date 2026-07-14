
# Tiered with Proration Config

Configuration for tiered pricing with proration

## Structure

`TieredWithProrationConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tiers` | [`TieredWithProrationTier[]`](../../doc/models/tiered-with-proration-tier.md) | Required | Tiers for rating based on total usage quantities into the specified tier with proration<br><br>**Constraints**: *Minimum Items*: `1` | getTiers(): array | setTiers(array tiers): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TieredWithProrationConfigBuilder;
use ApiReferenceLib\Models\Builders\TieredWithProrationTierBuilder;

$tieredWithProrationConfig = TieredWithProrationConfigBuilder::init(
    [
        TieredWithProrationTierBuilder::init(
            'tier_lower_bound2',
            'unit_amount4'
        )->build()
    ]
)->build();
```

