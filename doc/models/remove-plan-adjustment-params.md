
# Remove Plan Adjustment Params

## Structure

`RemovePlanAdjustmentParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `adjustmentId` | `string` | Required | The id of the adjustment to remove from on the plan. | getAdjustmentId(): string | setAdjustmentId(string adjustmentId): void |
| `planPhaseOrder` | `?int` | Optional | The phase to remove this adjustment from. | getPlanPhaseOrder(): ?int | setPlanPhaseOrder(?int planPhaseOrder): void |

## Example

```php
use ApiReferenceLib\Models\Builders\RemovePlanAdjustmentParamsBuilder;

$removePlanAdjustmentParams = RemovePlanAdjustmentParamsBuilder::init(
    'adjustment_id0'
)
    ->planPhaseOrder(78)
    ->build();
```

