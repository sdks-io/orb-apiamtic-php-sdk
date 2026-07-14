
# Tiered Package Pricing with Minimum Config

Configuration for tiered package pricing with minimum

## Structure

`TieredPackagePricingWithMinimumConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tiers` | [`TieredPackageWithMinimumTierItem[]`](../../doc/models/tiered-package-with-minimum-tier-item.md) | Required | Apply tiered pricing after rounding up the quantity to the package size. Tiers are defined using exclusive lower bounds.<br><br>**Constraints**: *Minimum Items*: `2` | getTiers(): array | setTiers(array tiers): void |
| `packageSize` | `float` | Required | - | getPackageSize(): float | setPackageSize(float packageSize): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TieredPackagePricingWithMinimumConfigBuilder;
use ApiReferenceLib\Models\Builders\TieredPackageWithMinimumTierItemBuilder;

$tieredPackagePricingWithMinimumConfig = TieredPackagePricingWithMinimumConfigBuilder::init(
    [
        TieredPackageWithMinimumTierItemBuilder::init(
            'tier_lower_bound2',
            'per_unit6',
            'minimum_amount4'
        )->build()
    ],
    172.68
)->build();
```

