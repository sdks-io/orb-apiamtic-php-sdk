
# Cumulative Grouped Bulk Dimension Value

Configuration for a dimension value entry

## Structure

`CumulativeGroupedBulkDimensionValue`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tierLowerBound` | `string` | Required | Tier lower bound | getTierLowerBound(): string | setTierLowerBound(string tierLowerBound): void |
| `groupingKey` | `string` | Required | Grouping key value<br><br>**Constraints**: *Minimum Length*: `1` | getGroupingKey(): string | setGroupingKey(string groupingKey): void |
| `unitAmount` | `string` | Required | Unit amount for this combination | getUnitAmount(): string | setUnitAmount(string unitAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CumulativeGroupedBulkDimensionValueBuilder;

$cumulativeGroupedBulkDimensionValue = CumulativeGroupedBulkDimensionValueBuilder::init(
    'tier_lower_bound0',
    'grouping_key8',
    'unit_amount2'
)->build();
```

