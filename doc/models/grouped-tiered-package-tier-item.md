
# Grouped Tiered Package Tier Item

Configuration for a single tier

## Structure

`GroupedTieredPackageTierItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tierLowerBound` | `string` | Required | - | getTierLowerBound(): string | setTierLowerBound(string tierLowerBound): void |
| `perUnit` | `string` | Required | Per package | getPerUnit(): string | setPerUnit(string perUnit): void |

## Example

```php
use ApiReferenceLib\Models\Builders\GroupedTieredPackageTierItemBuilder;

$groupedTieredPackageTierItem = GroupedTieredPackageTierItemBuilder::init(
    'tier_lower_bound2',
    'per_unit6'
)->build();
```

