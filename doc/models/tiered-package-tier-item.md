
# Tiered Package Tier Item

Configuration for a single tier with business logic

## Structure

`TieredPackageTierItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tierLowerBound` | `string` | Required | - | getTierLowerBound(): string | setTierLowerBound(string tierLowerBound): void |
| `perUnit` | `string` | Required | Price per package | getPerUnit(): string | setPerUnit(string perUnit): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TieredPackageTierItemBuilder;

$tieredPackageTierItem = TieredPackageTierItemBuilder::init(
    'tier_lower_bound6',
    'per_unit0'
)->build();
```

