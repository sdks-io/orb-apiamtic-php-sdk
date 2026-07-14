
# Max Group Tiered Package Config 1

Configuration for max_group_tiered_package pricing

## Structure

`MaxGroupTieredPackageConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tiers` | [`MaxGroupTieredTierItem[]`](../../doc/models/max-group-tiered-tier-item.md) | Required | Apply tiered pricing to the largest group after grouping with the provided key.<br><br>**Constraints**: *Minimum Items*: `2` | getTiers(): array | setTiers(array tiers): void |
| `packageSize` | `string` | Required | - | getPackageSize(): string | setPackageSize(string packageSize): void |
| `groupingKey` | `string` | Required | The event property used to group before tiering the group with the highest value<br><br>**Constraints**: *Minimum Length*: `1` | getGroupingKey(): string | setGroupingKey(string groupingKey): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MaxGroupTieredPackageConfig1Builder;
use ApiReferenceLib\Models\Builders\MaxGroupTieredTierItemBuilder;

$maxGroupTieredPackageConfig1 = MaxGroupTieredPackageConfig1Builder::init(
    [
        MaxGroupTieredTierItemBuilder::init(
            'tier_lower_bound2',
            'unit_amount4'
        )->build()
    ],
    'package_size8',
    'grouping_key0'
)->build();
```

