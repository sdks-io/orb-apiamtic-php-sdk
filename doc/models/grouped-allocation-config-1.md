
# Grouped Allocation Config 1

Configuration for grouped_allocation pricing

## Structure

`GroupedAllocationConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `groupingKey` | `string` | Required | How to determine the groups that should each be allocated some quantity<br><br>**Constraints**: *Minimum Length*: `1` | getGroupingKey(): string | setGroupingKey(string groupingKey): void |
| `overageUnitRate` | `string` | Required | Unit rate for post-allocation | getOverageUnitRate(): string | setOverageUnitRate(string overageUnitRate): void |
| `allocation` | `string` | Required | Usage allocation per group | getAllocation(): string | setAllocation(string allocation): void |

## Example

```php
use ApiReferenceLib\Models\Builders\GroupedAllocationConfig1Builder;

$groupedAllocationConfig1 = GroupedAllocationConfig1Builder::init(
    'grouping_key2',
    'overage_unit_rate8',
    'allocation8'
)->build();
```

