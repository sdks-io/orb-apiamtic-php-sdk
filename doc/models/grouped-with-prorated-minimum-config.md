
# Grouped with Prorated Minimum Config

Configuration for grouped with prorated minimum pricing

## Structure

`GroupedWithProratedMinimumConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `groupingKey` | `string` | Required | How to determine the groups that should each have a minimum<br><br>**Constraints**: *Minimum Length*: `1` | getGroupingKey(): string | setGroupingKey(string groupingKey): void |
| `unitRate` | `string` | Required | The amount to charge per unit | getUnitRate(): string | setUnitRate(string unitRate): void |
| `minimum` | `string` | Required | The minimum amount to charge per group | getMinimum(): string | setMinimum(string minimum): void |

## Example

```php
use ApiReferenceLib\Models\Builders\GroupedWithProratedMinimumConfigBuilder;

$groupedWithProratedMinimumConfig = GroupedWithProratedMinimumConfigBuilder::init(
    'grouping_key4',
    'unit_rate8',
    'minimum4'
)->build();
```

