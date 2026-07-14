
# Scalable Matrix with Tiered Pricing Config 1

Configuration for scalable_matrix_with_tiered_pricing pricing

## Structure

`ScalableMatrixWithTieredPricingConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tiers` | [`ScalableMatrixWithTieredTierEntry[]`](../../doc/models/scalable-matrix-with-tiered-tier-entry.md) | Required | **Constraints**: *Minimum Items*: `2` | getTiers(): array | setTiers(array tiers): void |
| `firstDimension` | `string` | Required | Used for the scalable matrix first dimension | getFirstDimension(): string | setFirstDimension(string firstDimension): void |
| `secondDimension` | `?string` | Optional | Used for the scalable matrix second dimension (optional) | getSecondDimension(): ?string | setSecondDimension(?string secondDimension): void |
| `matrixScalingFactors` | [`ScalableMatrixWithTieredScalingFactor[]`](../../doc/models/scalable-matrix-with-tiered-scaling-factor.md) | Required | Apply a scaling factor to each dimension<br><br>**Constraints**: *Minimum Items*: `1` | getMatrixScalingFactors(): array | setMatrixScalingFactors(array matrixScalingFactors): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ScalableMatrixWithTieredPricingConfig1Builder;
use ApiReferenceLib\Models\Builders\ScalableMatrixWithTieredTierEntryBuilder;
use ApiReferenceLib\Models\Builders\ScalableMatrixWithTieredScalingFactorBuilder;

$scalableMatrixWithTieredPricingConfig1 = ScalableMatrixWithTieredPricingConfig1Builder::init(
    [
        ScalableMatrixWithTieredTierEntryBuilder::init(
            'tier_lower_bound2',
            'unit_amount4'
        )->build()
    ],
    'first_dimension4',
    [
        ScalableMatrixWithTieredScalingFactorBuilder::init(
            'first_dimension_value8',
            'scaling_factor8'
        )
            ->secondDimensionValue('second_dimension_value6')
            ->build()
    ]
)
    ->secondDimension('second_dimension2')
    ->build();
```

