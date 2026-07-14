
# Bulk Tier

Configuration for a single bulk pricing tier

## Structure

`BulkTier`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `maximumUnits` | `?float` | Optional | Upper bound for this tier | getMaximumUnits(): ?float | setMaximumUnits(?float maximumUnits): void |
| `unitAmount` | `string` | Required | Amount per unit | getUnitAmount(): string | setUnitAmount(string unitAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\BulkTierBuilder;

$bulkTier = BulkTierBuilder::init(
    'unit_amount4'
)
    ->maximumUnits(110.76)
    ->build();
```

