
# Grouped with Min Max Thresholds Config 1

Configuration for grouped_with_min_max_thresholds pricing

## Structure

`GroupedWithMinMaxThresholdsConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `groupingKey` | `string` | Required | The event property used to group before applying thresholds<br><br>**Constraints**: *Minimum Length*: `1` | getGroupingKey(): string | setGroupingKey(string groupingKey): void |
| `perUnitRate` | `string` | Required | The base price charged per group | getPerUnitRate(): string | setPerUnitRate(string perUnitRate): void |
| `minimumCharge` | `string` | Required | The minimum amount to charge each group, regardless of usage | getMinimumCharge(): string | setMinimumCharge(string minimumCharge): void |
| `maximumCharge` | `string` | Required | The maximum amount to charge each group | getMaximumCharge(): string | setMaximumCharge(string maximumCharge): void |

## Example

```php
use ApiReferenceLib\Models\Builders\GroupedWithMinMaxThresholdsConfig1Builder;

$groupedWithMinMaxThresholdsConfig1 = GroupedWithMinMaxThresholdsConfig1Builder::init(
    'grouping_key2',
    'per_unit_rate6',
    'minimum_charge6',
    'maximum_charge6'
)->build();
```

