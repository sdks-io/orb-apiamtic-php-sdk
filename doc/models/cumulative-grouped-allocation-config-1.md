
# Cumulative Grouped Allocation Config 1

Configuration for cumulative_grouped_allocation pricing

## Structure

`CumulativeGroupedAllocationConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `groupingKey` | `string` | Required | The event property used to group usage before applying allocations<br><br>**Constraints**: *Minimum Length*: `1` | getGroupingKey(): string | setGroupingKey(string groupingKey): void |
| `groupAllocation` | `string` | Required | The allocation per individual group | getGroupAllocation(): string | setGroupAllocation(string groupAllocation): void |
| `cumulativeAllocation` | `string` | Required | The overall allocation across all groups | getCumulativeAllocation(): string | setCumulativeAllocation(string cumulativeAllocation): void |
| `unitAmount` | `string` | Required | The amount to charge for each unit outside of the allocation | getUnitAmount(): string | setUnitAmount(string unitAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CumulativeGroupedAllocationConfig1Builder;

$cumulativeGroupedAllocationConfig1 = CumulativeGroupedAllocationConfig1Builder::init(
    'grouping_key2',
    'group_allocation8',
    'cumulative_allocation4',
    'unit_amount6'
)->build();
```

