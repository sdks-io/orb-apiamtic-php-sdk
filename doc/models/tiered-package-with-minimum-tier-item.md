
# Tiered Package with Minimum Tier Item

Configuration for a single tier

## Structure

`TieredPackageWithMinimumTierItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tierLowerBound` | `string` | Required | - | getTierLowerBound(): string | setTierLowerBound(string tierLowerBound): void |
| `perUnit` | `string` | Required | - | getPerUnit(): string | setPerUnit(string perUnit): void |
| `minimumAmount` | `string` | Required | - | getMinimumAmount(): string | setMinimumAmount(string minimumAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TieredPackageWithMinimumTierItemBuilder;

$tieredPackageWithMinimumTierItem = TieredPackageWithMinimumTierItemBuilder::init(
    'tier_lower_bound2',
    'per_unit6',
    'minimum_amount4'
)->build();
```

