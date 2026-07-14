
# Scalable Matrix with Unit Scaling Factor

Configuration for a single matrix scaling factor

## Structure

`ScalableMatrixWithUnitScalingFactor`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `firstDimensionValue` | `string` | Required | - | getFirstDimensionValue(): string | setFirstDimensionValue(string firstDimensionValue): void |
| `secondDimensionValue` | `?string` | Optional | - | getSecondDimensionValue(): ?string | setSecondDimensionValue(?string secondDimensionValue): void |
| `scalingFactor` | `string` | Required | - | getScalingFactor(): string | setScalingFactor(string scalingFactor): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ScalableMatrixWithUnitScalingFactorBuilder;

$scalableMatrixWithUnitScalingFactor = ScalableMatrixWithUnitScalingFactorBuilder::init(
    'first_dimension_value6',
    'scaling_factor4'
)
    ->secondDimensionValue('second_dimension_value2')
    ->build();
```

