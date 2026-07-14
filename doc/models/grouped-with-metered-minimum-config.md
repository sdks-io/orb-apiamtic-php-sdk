
# Grouped with Metered Minimum Config

Configuration for grouped with metered minimum pricing

## Structure

`GroupedWithMeteredMinimumConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `groupingKey` | `string` | Required | Used to partition the usage into groups. The minimum amount is applied to each group.<br><br>**Constraints**: *Minimum Length*: `1` | getGroupingKey(): string | setGroupingKey(string groupingKey): void |
| `pricingKey` | `string` | Required | Used to determine the unit rate | getPricingKey(): string | setPricingKey(string pricingKey): void |
| `scalingKey` | `string` | Required | Used to determine the unit rate scaling factor | getScalingKey(): string | setScalingKey(string scalingKey): void |
| `scalingFactors` | [`GroupedWithMeteredMinimumScalingFactorItem[]`](../../doc/models/grouped-with-metered-minimum-scaling-factor-item.md) | Required | Scale the unit rates by the scaling factor.<br><br>**Constraints**: *Minimum Items*: `1` | getScalingFactors(): array | setScalingFactors(array scalingFactors): void |
| `unitAmounts` | [`GroupedWithMeteredMinimumUnitAmountItem[]`](../../doc/models/grouped-with-metered-minimum-unit-amount-item.md) | Required | Apply per unit pricing to each pricing value. The minimum amount is applied any unmatched usage.<br><br>**Constraints**: *Minimum Items*: `1` | getUnitAmounts(): array | setUnitAmounts(array unitAmounts): void |
| `minimumUnitAmount` | `string` | Required | The minimum amount to charge per group per unit | getMinimumUnitAmount(): string | setMinimumUnitAmount(string minimumUnitAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\GroupedWithMeteredMinimumConfigBuilder;
use ApiReferenceLib\Models\Builders\GroupedWithMeteredMinimumScalingFactorItemBuilder;
use ApiReferenceLib\Models\Builders\GroupedWithMeteredMinimumUnitAmountItemBuilder;

$groupedWithMeteredMinimumConfig = GroupedWithMeteredMinimumConfigBuilder::init(
    'grouping_key8',
    'pricing_key2',
    'scaling_key0',
    [
        GroupedWithMeteredMinimumScalingFactorItemBuilder::init(
            'scaling_value4',
            'scaling_factor4'
        )->build()
    ],
    [
        GroupedWithMeteredMinimumUnitAmountItemBuilder::init(
            'pricing_value6',
            'unit_amount2'
        )->build()
    ],
    'minimum_unit_amount2'
)->build();
```

