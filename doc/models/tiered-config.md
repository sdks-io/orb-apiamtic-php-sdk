
# Tiered Config

Configuration for tiered pricing

## Structure

`TieredConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tiers` | [`Tier[]`](../../doc/models/tier.md) | Required | Tiers for rating based on total usage quantities into the specified tier<br><br>**Constraints**: *Minimum Items*: `1` | getTiers(): array | setTiers(array tiers): void |
| `prorated` | `?bool` | Optional | If true, subtotals from this price are prorated based on the service period<br><br>**Default**: `false` | getProrated(): ?bool | setProrated(?bool prorated): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TieredConfigBuilder;
use ApiReferenceLib\Models\Builders\TierBuilder;

$tieredConfig = TieredConfigBuilder::init(
    [
        TierBuilder::init(
            183.82,
            'unit_amount4'
        )
            ->lastUnit(4.86)
            ->build()
    ]
)
    ->prorated(false)
    ->build();
```

