
# Tiered Total Threshold

Configuration for a single threshold

## Structure

`TieredTotalThreshold`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `threshold` | `string` | Required | - | getThreshold(): string | setThreshold(string threshold): void |
| `totalAmount` | `string` | Required | Total amount for this threshold | getTotalAmount(): string | setTotalAmount(string totalAmount): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TieredTotalThresholdBuilder;

$tieredTotalThreshold = TieredTotalThresholdBuilder::init(
    'threshold4',
    'total_amount2'
)->build();
```

