
# Bulk Tier with Proration

Configuration for a single bulk pricing tier with proration

## Structure

`BulkTierWithProration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tierLowerBound` | `?string` | Optional | The lower bound for this tier | getTierLowerBound(): ?string | setTierLowerBound(?string tierLowerBound): void |
| `unitAmount` | `string` | Required | Cost per unit | getUnitAmount(): string | setUnitAmount(string unitAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\BulkTierWithProrationBuilder;

$bulkTierWithProration = BulkTierWithProrationBuilder::init(
    'unit_amount2'
)
    ->tierLowerBound('tier_lower_bound0')
    ->build();
```

