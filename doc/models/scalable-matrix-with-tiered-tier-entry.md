
# Scalable Matrix with Tiered Tier Entry

Configuration for a single tier entry with business logic

## Structure

`ScalableMatrixWithTieredTierEntry`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tierLowerBound` | `string` | Required | - | getTierLowerBound(): string | setTierLowerBound(string tierLowerBound): void |
| `unitAmount` | `string` | Required | - | getUnitAmount(): string | setUnitAmount(string unitAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ScalableMatrixWithTieredTierEntryBuilder;

$scalableMatrixWithTieredTierEntry = ScalableMatrixWithTieredTierEntryBuilder::init(
    'tier_lower_bound8',
    'unit_amount0'
)->build();
```

