
# Scalable Matrix with Tiered Scaling Factor

Configuration for a single matrix scaling factor

## Structure

`ScalableMatrixWithTieredScalingFactor`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `firstDimensionValue` | `string` | Required | - | getFirstDimensionValue(): string | setFirstDimensionValue(string firstDimensionValue): void |
| `secondDimensionValue` | `?string` | Optional | - | getSecondDimensionValue(): ?string | setSecondDimensionValue(?string secondDimensionValue): void |
| `scalingFactor` | `string` | Required | - | getScalingFactor(): string | setScalingFactor(string scalingFactor): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ScalableMatrixWithTieredScalingFactorBuilder;

$scalableMatrixWithTieredScalingFactor = ScalableMatrixWithTieredScalingFactorBuilder::init(
    'first_dimension_value6',
    'scaling_factor6'
)
    ->secondDimensionValue('second_dimension_value4')
    ->build();
```

