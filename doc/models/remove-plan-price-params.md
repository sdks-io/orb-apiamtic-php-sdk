
# Remove Plan Price Params

## Structure

`RemovePlanPriceParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `priceId` | `string` | Required | The id of the price to remove from the plan. | getPriceId(): string | setPriceId(string priceId): void |
| `planPhaseOrder` | `?int` | Optional | The phase to remove this price from. | getPlanPhaseOrder(): ?int | setPlanPhaseOrder(?int planPhaseOrder): void |

## Example

```php
use ApiReferenceLib\Models\Builders\RemovePlanPriceParamsBuilder;

$removePlanPriceParams = RemovePlanPriceParamsBuilder::init(
    'price_id6'
)
    ->planPhaseOrder(68)
    ->build();
```

