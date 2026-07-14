
# Bulk Config

Configuration for bulk pricing

## Structure

`BulkConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tiers` | [`BulkTier[]`](../../doc/models/bulk-tier.md) | Required | Bulk tiers for rating based on total usage volume<br><br>**Constraints**: *Minimum Items*: `1` | getTiers(): array | setTiers(array tiers): void |

## Example

```php
use ApiReferenceLib\Models\Builders\BulkConfigBuilder;
use ApiReferenceLib\Models\Builders\BulkTierBuilder;

$bulkConfig = BulkConfigBuilder::init(
    [
        BulkTierBuilder::init(
            'unit_amount4'
        )
            ->maximumUnits(26.26)
            ->build()
    ]
)->build();
```

