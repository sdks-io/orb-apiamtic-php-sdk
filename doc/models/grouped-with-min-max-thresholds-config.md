
# Grouped with Min Max Thresholds Config

Configuration for grouped with minimum and maximum thresholds pricing

## Structure

`GroupedWithMinMaxThresholdsConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `groupingKey` | `string` | Required | The event property used to group before applying thresholds<br><br>**Constraints**: *Minimum Length*: `1` | getGroupingKey(): string | setGroupingKey(string groupingKey): void |
| `perUnitRate` | `string` | Required | The base price charged per group | getPerUnitRate(): string | setPerUnitRate(string perUnitRate): void |
| `minimumCharge` | `string` | Required | The minimum amount to charge each group, regardless of usage | getMinimumCharge(): string | setMinimumCharge(string minimumCharge): void |
| `maximumCharge` | `string` | Required | The maximum amount to charge each group | getMaximumCharge(): string | setMaximumCharge(string maximumCharge): void |

## Example

```php
use ApiReferenceLib\Models\Builders\GroupedWithMinMaxThresholdsConfigBuilder;

$groupedWithMinMaxThresholdsConfig = GroupedWithMinMaxThresholdsConfigBuilder::init(
    'grouping_key2',
    'per_unit_rate6',
    'minimum_charge6',
    'maximum_charge6'
)->build();
```

