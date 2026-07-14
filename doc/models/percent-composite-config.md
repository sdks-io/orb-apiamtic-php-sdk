
# Percent Composite Config

Configuration for a percent composite price.

Charges `percent` of the sum of upstream subtotals matched by this
price's composite filters. Optional `minimum_amount` and `maximum_amount` clamp the
computed amount — leave both null for a pure pass-through percentage.

Canonical bounded use case — service charge of the form
"monthly fee = greater of X% of usage and $A, capped at $B":

    PercentCompositeConfig(
        percent=Decimal("0.08"),
        minimum_amount=MonetaryAmount(Decimal("5000")),
        maximum_amount=MonetaryAmount(Decimal("50000")),
    )
    
    upstream sum $0          → fee $5,000 (minimum_amount)
    upstream sum $50,000     → fee $5,000 (minimum_amount; 8% = $4K < minimum_amount)
    upstream sum $100,000    → fee $8,000 (within bounds)
    upstream sum $1,000,000  → fee $50,000 (maximum_amount)

## Structure

`PercentCompositeConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `percent` | `float` | Required | Fraction of the component subtotals to charge (0 < percent <= 1).<br><br>**Constraints**: `> 0`, `<= 1` | getPercent(): float | setPercent(float percent): void |
| `minimumAmount` | `?string` | Optional | Minimum amount to charge. If unset, the fee is bounded below by 0. | getMinimumAmount(): ?string | setMinimumAmount(?string minimumAmount): void |
| `maximumAmount` | `?string` | Optional | Maximum amount to charge. If unset, the fee has no upper bound. | getMaximumAmount(): ?string | setMaximumAmount(?string maximumAmount): void |
| `prorated` | `?bool` | Optional | If true, the minimum_amount is prorated based on the service period. The maximum_amount is an absolute cap (never prorated), and the percent applied to upstream subtotals is never prorated either. | getProrated(): ?bool | setProrated(?bool prorated): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PercentCompositeConfigBuilder;

$percentCompositeConfig = PercentCompositeConfigBuilder::init(
    1
)
    ->minimumAmount('minimum_amount8')
    ->maximumAmount('maximum_amount0')
    ->prorated(false)
    ->build();
```

