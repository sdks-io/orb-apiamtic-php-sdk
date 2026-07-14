
# Tiered Pricing with Minimum Tier Item

Configuration for a single tier

## Structure

`TieredPricingWithMinimumTierItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tierLowerBound` | `string` | Required | - | getTierLowerBound(): string | setTierLowerBound(string tierLowerBound): void |
| `unitAmount` | `string` | Required | Per unit amount | getUnitAmount(): string | setUnitAmount(string unitAmount): void |
| `minimumAmount` | `string` | Required | - | getMinimumAmount(): string | setMinimumAmount(string minimumAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TieredPricingWithMinimumTierItemBuilder;

$tieredPricingWithMinimumTierItem = TieredPricingWithMinimumTierItemBuilder::init(
    'tier_lower_bound0',
    'unit_amount2',
    'minimum_amount4'
)->build();
```

