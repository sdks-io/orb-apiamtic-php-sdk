
# Grouped with Metered Minimum Scaling Factor Item

Configuration for a scaling factor

## Structure

`GroupedWithMeteredMinimumScalingFactorItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `scalingValue` | `string` | Required | - | getScalingValue(): string | setScalingValue(string scalingValue): void |
| `scalingFactor` | `string` | Required | - | getScalingFactor(): string | setScalingFactor(string scalingFactor): void |

## Example

```php
use ApiReferenceLib\Models\Builders\GroupedWithMeteredMinimumScalingFactorItemBuilder;

$groupedWithMeteredMinimumScalingFactorItem = GroupedWithMeteredMinimumScalingFactorItemBuilder::init(
    'scaling_value0',
    'scaling_factor0'
)->build();
```

