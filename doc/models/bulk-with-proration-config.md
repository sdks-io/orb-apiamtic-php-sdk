
# Bulk with Proration Config

Configuration for bulk pricing with proration

## Structure

`BulkWithProrationConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tiers` | [`BulkTierWithProration[]`](../../doc/models/bulk-tier-with-proration.md) | Required | Bulk tiers for rating based on total usage volume<br><br>**Constraints**: *Minimum Items*: `2` | getTiers(): array | setTiers(array tiers): void |

## Example

```php
use ApiReferenceLib\Models\Builders\BulkWithProrationConfigBuilder;
use ApiReferenceLib\Models\Builders\BulkTierWithProrationBuilder;

$bulkWithProrationConfig = BulkWithProrationConfigBuilder::init(
    [
        BulkTierWithProrationBuilder::init(
            'unit_amount4'
        )
            ->tierLowerBound('tier_lower_bound2')
            ->build()
    ]
)->build();
```

