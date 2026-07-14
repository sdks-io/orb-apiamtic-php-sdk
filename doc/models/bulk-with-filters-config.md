
# Bulk with Filters Config

Bulk pricing with event filtering applies bulk pricing tiers based on total usage volume,
but only charges for events that match specified property filters.

How it works:

1. **Tier Selection**: Uses the customer's total usage quantity to determine which bulk pricing tier applies
2. **Event Filtering**: Only counts events where the specified property filters match (supports single or multiple filters)
3. **Billing**: Charges the filtered quantity at the rate determined by the total usage tier

Example:

- Total usage: 150 events
- Bulk tiers: 0-99 = $1.00, 100+ = $0.80
- Filters: region="us-east-1" AND environment="production"
- Filtered events: 75 events matching both filters
- Result: 75 events × $0.80 = $60.00 (rate determined by 150 total, but only 75 charged)

This allows customers to get bulk discounts based on their total volume while only paying
for usage in specific regions, environments, or other filtered categories.

## Structure

`BulkWithFiltersConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tiers` | [`BulkWithFiltersTier[]`](../../doc/models/bulk-with-filters-tier.md) | Required | Bulk tiers for rating based on total usage volume<br><br>**Constraints**: *Minimum Items*: `2` | getTiers(): array | setTiers(array tiers): void |
| `filters` | [`FilterRule[]`](../../doc/models/filter-rule.md) | Required | Property filters to apply (all must match)<br><br>**Constraints**: *Minimum Items*: `1` | getFilters(): array | setFilters(array filters): void |

## Example

```php
use ApiReferenceLib\Models\Builders\BulkWithFiltersConfigBuilder;
use ApiReferenceLib\Models\Builders\BulkWithFiltersTierBuilder;
use ApiReferenceLib\Models\Builders\FilterRuleBuilder;

$bulkWithFiltersConfig = BulkWithFiltersConfigBuilder::init(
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

