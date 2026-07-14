
# Grouped Allocation Config

Configuration for grouped allocation pricing

## Structure

`GroupedAllocationConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `groupingKey` | `string` | Required | How to determine the groups that should each be allocated some quantity<br><br>**Constraints**: *Minimum Length*: `1` | getGroupingKey(): string | setGroupingKey(string groupingKey): void |
| `overageUnitRate` | `string` | Required | Unit rate for post-allocation | getOverageUnitRate(): string | setOverageUnitRate(string overageUnitRate): void |
| `allocation` | `string` | Required | Usage allocation per group | getAllocation(): string | setAllocation(string allocation): void |

## Example

```php
use ApiReferenceLib\Models\Builders\GroupedAllocationConfigBuilder;

$groupedAllocationConfig = GroupedAllocationConfigBuilder::init(
    'grouping_key0',
    'overage_unit_rate6',
    'allocation6'
)->build();
```

