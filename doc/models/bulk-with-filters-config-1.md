
# Bulk with Filters Config 1

Configuration for bulk_with_filters pricing

## Structure

`BulkWithFiltersConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tiers` | [`BulkWithFiltersTier[]`](../../doc/models/bulk-with-filters-tier.md) | Required | Bulk tiers for rating based on total usage volume<br><br>**Constraints**: *Minimum Items*: `2` | getTiers(): array | setTiers(array tiers): void |
| `filters` | [`FilterRule[]`](../../doc/models/filter-rule.md) | Required | Property filters to apply (all must match)<br><br>**Constraints**: *Minimum Items*: `1` | getFilters(): array | setFilters(array filters): void |

## Example

```php
use ApiReferenceLib\Models\Builders\BulkWithFiltersConfig1Builder;
use ApiReferenceLib\Models\Builders\BulkWithFiltersTierBuilder;
use ApiReferenceLib\Models\Builders\FilterRuleBuilder;

$bulkWithFiltersConfig1 = BulkWithFiltersConfig1Builder::init(
    [
        BulkWithFiltersTierBuilder::init(
            'unit_amount4'
        )
            ->tierLowerBound('tier_lower_bound2')
            ->build()
    ],
    [
        FilterRuleBuilder::init(
            'property_key4',
            'property_value8'
        )->build()
    ]
)->build();
```

