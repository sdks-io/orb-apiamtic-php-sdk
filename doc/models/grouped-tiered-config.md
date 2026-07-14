
# Grouped Tiered Config

Configuration for grouped tiered pricing

## Structure

`GroupedTieredConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tiers` | [`GroupedTieredTier[]`](../../doc/models/grouped-tiered-tier.md) | Required | Apply tiered pricing to each segment generated after grouping with the provided key<br><br>**Constraints**: *Minimum Items*: `2` | getTiers(): array | setTiers(array tiers): void |
| `groupingKey` | `string` | Required | The billable metric property used to group before tiering<br><br>**Constraints**: *Minimum Length*: `1` | getGroupingKey(): string | setGroupingKey(string groupingKey): void |

## Example

```php
use ApiReferenceLib\Models\Builders\GroupedTieredConfigBuilder;
use ApiReferenceLib\Models\Builders\GroupedTieredTierBuilder;

$groupedTieredConfig = GroupedTieredConfigBuilder::init(
    [
        GroupedTieredTierBuilder::init(
            'tier_lower_bound2',
            'unit_amount4'
        )->build()
    ],
    'grouping_key6'
)->build();
```

