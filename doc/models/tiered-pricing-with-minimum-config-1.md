
# Tiered Pricing with Minimum Config 1

Configuration for tiered_with_minimum pricing

## Structure

`TieredPricingWithMinimumConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tiers` | [`TieredPricingWithMinimumTierItem[]`](../../doc/models/tiered-pricing-with-minimum-tier-item.md) | Required | Tiered pricing with a minimum amount dependent on the volume tier. Tiers are defined using exclusive lower bounds.<br><br>**Constraints**: *Minimum Items*: `2` | getTiers(): array | setTiers(array tiers): void |
| `hideZeroAmountTiers` | `?bool` | Optional | If true, tiers with an accrued amount of 0 will not be included in the rating. | getHideZeroAmountTiers(): ?bool | setHideZeroAmountTiers(?bool hideZeroAmountTiers): void |
| `prorate` | `?bool` | Optional | If true, the unit price will be prorated to the billing period | getProrate(): ?bool | setProrate(?bool prorate): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TieredPricingWithMinimumConfig1Builder;
use ApiReferenceLib\Models\Builders\TieredPricingWithMinimumTierItemBuilder;

$tieredPricingWithMinimumConfig1 = TieredPricingWithMinimumConfig1Builder::init(
    [
        TieredPricingWithMinimumTierItemBuilder::init(
            'tier_lower_bound2',
            'unit_amount4',
            'minimum_amount4'
        )->build()
    ]
)
    ->hideZeroAmountTiers(false)
    ->prorate(false)
    ->build();
```

