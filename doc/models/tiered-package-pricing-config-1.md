
# Tiered Package Pricing Config 1

Configuration for tiered_package pricing

## Structure

`TieredPackagePricingConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tiers` | [`TieredPackageTierItem[]`](../../doc/models/tiered-package-tier-item.md) | Required | Apply tiered pricing after rounding up the quantity to the package size. Tiers are defined using exclusive lower bounds. The tier bounds are defined based on the total quantity rather than the number of packages, so they must be multiples of the package size.<br><br>**Constraints**: *Minimum Items*: `2` | getTiers(): array | setTiers(array tiers): void |
| `packageSize` | `string` | Required | - | getPackageSize(): string | setPackageSize(string packageSize): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TieredPackagePricingConfig1Builder;
use ApiReferenceLib\Models\Builders\TieredPackageTierItemBuilder;

$tieredPackagePricingConfig1 = TieredPackagePricingConfig1Builder::init(
    [
        TieredPackageTierItemBuilder::init(
            'tier_lower_bound2',
            'per_unit6'
        )->build()
    ],
    'package_size6'
)->build();
```

