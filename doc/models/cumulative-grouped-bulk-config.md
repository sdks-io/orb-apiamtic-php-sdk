
# Cumulative Grouped Bulk Config

Configuration for cumulative grouped bulk pricing

## Structure

`CumulativeGroupedBulkConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `group` | `string` | Required | - | getGroup(): string | setGroup(string group): void |
| `dimensionValues` | [`CumulativeGroupedBulkDimensionValue[]`](../../doc/models/cumulative-grouped-bulk-dimension-value.md) | Required | Each tier lower bound must have the same group of values.<br><br>**Constraints**: *Minimum Items*: `1` | getDimensionValues(): array | setDimensionValues(array dimensionValues): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CumulativeGroupedBulkConfigBuilder;
use ApiReferenceLib\Models\Builders\CumulativeGroupedBulkDimensionValueBuilder;

$cumulativeGroupedBulkConfig = CumulativeGroupedBulkConfigBuilder::init(
    'group4',
    [
        CumulativeGroupedBulkDimensionValueBuilder::init(
            'tier_lower_bound4',
            'grouping_key2',
            'unit_amount6'
        )->build()
    ]
)->build();
```

