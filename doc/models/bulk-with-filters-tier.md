
# Bulk with Filters Tier

Configuration for a single bulk pricing tier

## Structure

`BulkWithFiltersTier`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tierLowerBound` | `?string` | Optional | The lower bound for this tier | getTierLowerBound(): ?string | setTierLowerBound(?string tierLowerBound): void |
| `unitAmount` | `string` | Required | Amount per unit | getUnitAmount(): string | setUnitAmount(string unitAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\BulkWithFiltersTierBuilder;

$bulkWithFiltersTier = BulkWithFiltersTierBuilder::init(
    'unit_amount4'
)
    ->tierLowerBound('tier_lower_bound2')
    ->build();
```

