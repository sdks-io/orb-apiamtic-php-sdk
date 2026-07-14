
# Tiered Package Pricing with Minimum Config 1

Configuration for tiered_package_with_minimum pricing

## Structure

`TieredPackagePricingWithMinimumConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tiers` | [`TieredPackageWithMinimumTierItem[]`](../../doc/models/tiered-package-with-minimum-tier-item.md) | Required | Apply tiered pricing after rounding up the quantity to the package size. Tiers are defined using exclusive lower bounds.<br><br>**Constraints**: *Minimum Items*: `2` | getTiers(): array | setTiers(array tiers): void |
| `packageSize` | `float` | Required | - | getPackageSize(): float | setPackageSize(float packageSize): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TieredPackagePricingWithMinimumConfig1Builder;
use ApiReferenceLib\Models\Builders\TieredPackageWithMinimumTierItemBuilder;

$tieredPackagePricingWithMinimumConfig1 = TieredPackagePricingWithMinimumConfig1Builder::init(
    [
        TieredPackageWithMinimumTierItemBuilder::init(
            'tier_lower_bound2',
            'per_unit6',
            'minimum_amount4'
        )->build()
    ],
    71.52
)->build();
```

