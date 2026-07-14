
# Unschedule Fixed Fee Quantity Change Params

## Structure

`UnscheduleFixedFeeQuantityChangeParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `priceId` | `string` | Required | Price for which the updates should be cleared. Must be a fixed fee. | getPriceId(): string | setPriceId(string priceId): void |

## Example

```php
use ApiReferenceLib\Models\Builders\UnscheduleFixedFeeQuantityChangeParamsBuilder;

$unscheduleFixedFeeQuantityChangeParams = UnscheduleFixedFeeQuantityChangeParamsBuilder::init(
    'price_id4'
)->build();
```

