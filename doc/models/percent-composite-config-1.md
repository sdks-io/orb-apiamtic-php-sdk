
# Percent Composite Config 1

Configuration for percent pricing

## Structure

`PercentCompositeConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `percent` | `float` | Required | Fraction of the component subtotals to charge (0 < percent <= 1).<br><br>**Constraints**: `> 0`, `<= 1` | getPercent(): float | setPercent(float percent): void |
| `minimumAmount` | `?string` | Optional | Minimum amount to charge. If unset, the fee is bounded below by 0. | getMinimumAmount(): ?string | setMinimumAmount(?string minimumAmount): void |
| `maximumAmount` | `?string` | Optional | Maximum amount to charge. If unset, the fee has no upper bound. | getMaximumAmount(): ?string | setMaximumAmount(?string maximumAmount): void |
| `prorated` | `?bool` | Optional | If true, the minimum_amount is prorated based on the service period. The maximum_amount is an absolute cap (never prorated), and the percent applied to upstream subtotals is never prorated either. | getProrated(): ?bool | setProrated(?bool prorated): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PercentCompositeConfig1Builder;

$percentCompositeConfig1 = PercentCompositeConfig1Builder::init(
    1
)
    ->minimumAmount('minimum_amount0')
    ->maximumAmount('maximum_amount8')
    ->prorated(false)
    ->build();
```

