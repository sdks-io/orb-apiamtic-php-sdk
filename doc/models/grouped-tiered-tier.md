
# Grouped Tiered Tier

Configuration for a single tier

## Structure

`GroupedTieredTier`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tierLowerBound` | `string` | Required | - | getTierLowerBound(): string | setTierLowerBound(string tierLowerBound): void |
| `unitAmount` | `string` | Required | Per unit amount | getUnitAmount(): string | setUnitAmount(string unitAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\GroupedTieredTierBuilder;

$groupedTieredTier = GroupedTieredTierBuilder::init(
    'tier_lower_bound8',
    'unit_amount0'
)->build();
```

