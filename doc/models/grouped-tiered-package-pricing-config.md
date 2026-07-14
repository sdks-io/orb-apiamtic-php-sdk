
# Grouped Tiered Package Pricing Config

Configuration for grouped tiered package pricing

## Structure

`GroupedTieredPackagePricingConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tiers` | [`GroupedTieredPackageTierItem[]`](../../doc/models/grouped-tiered-package-tier-item.md) | Required | Apply tiered pricing after rounding up the quantity to the package size. Tiers are defined using exclusive lower bounds.<br><br>**Constraints**: *Minimum Items*: `2` | getTiers(): array | setTiers(array tiers): void |
| `packageSize` | `string` | Required | - | getPackageSize(): string | setPackageSize(string packageSize): void |
| `groupingKey` | `string` | Required | The event property used to group before tiering<br><br>**Constraints**: *Minimum Length*: `1` | getGroupingKey(): string | setGroupingKey(string groupingKey): void |

## Example

```php
use ApiReferenceLib\Models\Builders\GroupedTieredPackagePricingConfigBuilder;
use ApiReferenceLib\Models\Builders\GroupedTieredPackageTierItemBuilder;

$groupedTieredPackagePricingConfig = GroupedTieredPackagePricingConfigBuilder::init(
    [
        GroupedTieredPackageTierItemBuilder::init(
            'tier_lower_bound2',
            'per_unit6'
        )->build()
    ],
    'package_size0',
    'grouping_key2'
)->build();
```

