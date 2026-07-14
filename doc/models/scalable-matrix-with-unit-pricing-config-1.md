
# Scalable Matrix with Unit Pricing Config 1

Configuration for scalable_matrix_with_unit_pricing pricing

## Structure

`ScalableMatrixWithUnitPricingConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `groupingKey` | `?string` | Optional | The property used to group this price<br><br>**Constraints**: *Minimum Length*: `1` | getGroupingKey(): ?string | setGroupingKey(?string groupingKey): void |
| `unitPrice` | `string` | Required | The final unit price to rate against the output of the matrix | getUnitPrice(): string | setUnitPrice(string unitPrice): void |
| `firstDimension` | `string` | Required | Used to determine the unit rate | getFirstDimension(): string | setFirstDimension(string firstDimension): void |
| `secondDimension` | `?string` | Optional | Used to determine the unit rate (optional) | getSecondDimension(): ?string | setSecondDimension(?string secondDimension): void |
| `matrixScalingFactors` | [`ScalableMatrixWithUnitScalingFactor[]`](../../doc/models/scalable-matrix-with-unit-scaling-factor.md) | Required | Apply a scaling factor to each dimension<br><br>**Constraints**: *Minimum Items*: `1` | getMatrixScalingFactors(): array | setMatrixScalingFactors(array matrixScalingFactors): void |
| `prorate` | `?bool` | Optional | If true, the unit price will be prorated to the billing period<br><br>**Default**: `false` | getProrate(): ?bool | setProrate(?bool prorate): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ScalableMatrixWithUnitPricingConfig1Builder;
use ApiReferenceLib\Models\Builders\ScalableMatrixWithUnitScalingFactorBuilder;

$scalableMatrixWithUnitPricingConfig1 = ScalableMatrixWithUnitPricingConfig1Builder::init(
    'unit_price0',
    'first_dimension8',
    [
        ScalableMatrixWithUnitScalingFactorBuilder::init(
            'first_dimension_value8',
            'scaling_factor8'
        )
            ->secondDimensionValue('second_dimension_value6')
            ->build()
    ]
)
    ->groupingKey('grouping_key4')
    ->secondDimension('second_dimension0')
    ->prorate(false)
    ->build();
```

