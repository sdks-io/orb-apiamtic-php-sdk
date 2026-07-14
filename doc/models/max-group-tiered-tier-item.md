
# Max Group Tiered Tier Item

Configuration for a single tier

## Structure

`MaxGroupTieredTierItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tierLowerBound` | `string` | Required | - | getTierLowerBound(): string | setTierLowerBound(string tierLowerBound): void |
| `unitAmount` | `string` | Required | Per unit amount | getUnitAmount(): string | setUnitAmount(string unitAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MaxGroupTieredTierItemBuilder;

$maxGroupTieredTierItem = MaxGroupTieredTierItemBuilder::init(
    'tier_lower_bound0',
    'unit_amount2'
)->build();
```

