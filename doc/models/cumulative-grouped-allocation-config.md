
# Cumulative Grouped Allocation Config

Configuration for cumulative grouped allocation pricing.

This rating function groups usage by a grouping key and applies both per-group
and cumulative allocations. For each group (ordered by group value), it calculates
the larger of the group overage and the incremental cumulative overage.

## Structure

`CumulativeGroupedAllocationConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `groupingKey` | `string` | Required | The event property used to group usage before applying allocations<br><br>**Constraints**: *Minimum Length*: `1` | getGroupingKey(): string | setGroupingKey(string groupingKey): void |
| `groupAllocation` | `string` | Required | The allocation per individual group | getGroupAllocation(): string | setGroupAllocation(string groupAllocation): void |
| `cumulativeAllocation` | `string` | Required | The overall allocation across all groups | getCumulativeAllocation(): string | setCumulativeAllocation(string cumulativeAllocation): void |
| `unitAmount` | `string` | Required | The amount to charge for each unit outside of the allocation | getUnitAmount(): string | setUnitAmount(string unitAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CumulativeGroupedAllocationConfigBuilder;

$cumulativeGroupedAllocationConfig = CumulativeGroupedAllocationConfigBuilder::init(
    'grouping_key8',
    'group_allocation4',
    'cumulative_allocation0',
    'unit_amount2'
)->build();
```

