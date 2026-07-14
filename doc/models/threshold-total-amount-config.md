
# Threshold Total Amount Config

Configuration for tiered total pricing

## Structure

`ThresholdTotalAmountConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `consumptionTable` | [`TieredTotalThreshold[]`](../../doc/models/tiered-total-threshold.md) | Required | When the quantity consumed passes a provided threshold, the configured total will be charged<br><br>**Constraints**: *Minimum Items*: `2` | getConsumptionTable(): array | setConsumptionTable(array consumptionTable): void |
| `prorate` | `?bool` | Optional | If true, the unit price will be prorated to the billing period<br><br>**Default**: `false` | getProrate(): ?bool | setProrate(?bool prorate): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ThresholdTotalAmountConfigBuilder;
use ApiReferenceLib\Models\Builders\TieredTotalThresholdBuilder;

$thresholdTotalAmountConfig = ThresholdTotalAmountConfigBuilder::init(
    [
        TieredTotalThresholdBuilder::init(
            'threshold8',
            'total_amount6'
        )->build()
    ]
)
    ->prorate(false)
    ->build();
```

