
# Grouped with Prorated Minimum Config 1

Configuration for grouped_with_prorated_minimum pricing

## Structure

`GroupedWithProratedMinimumConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `groupingKey` | `string` | Required | How to determine the groups that should each have a minimum<br><br>**Constraints**: *Minimum Length*: `1` | getGroupingKey(): string | setGroupingKey(string groupingKey): void |
| `unitRate` | `string` | Required | The amount to charge per unit | getUnitRate(): string | setUnitRate(string unitRate): void |
| `minimum` | `string` | Required | The minimum amount to charge per group | getMinimum(): string | setMinimum(string minimum): void |

## Example

```php
use ApiReferenceLib\Models\Builders\GroupedWithProratedMinimumConfig1Builder;

$groupedWithProratedMinimumConfig1 = GroupedWithProratedMinimumConfig1Builder::init(
    'grouping_key6',
    'unit_rate0',
    'minimum2'
)->build();
```

