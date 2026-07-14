
# Plan Phase Amount Discount Adjustment

*This model accepts additional fields of type array.*

## Structure

`PlanPhaseAmountDiscountAdjustment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `isInvoiceLevel` | `bool` | Required | True for adjustments that apply to an entire invoice, false for adjustments that apply to only one price. | getIsInvoiceLevel(): bool | setIsInvoiceLevel(bool isInvoiceLevel): void |
| `filters` | [`PriceFilter[]`](../../doc/models/price-filter.md) | Required | The filters that determine which prices to apply this adjustment to. | getFilters(): array | setFilters(array filters): void |
| `appliesToPriceIds` | `string[]` | Required | The price IDs that this adjustment applies to. | getAppliesToPriceIds(): array | setAppliesToPriceIds(array appliesToPriceIds): void |
| `reason` | `?string` | Required | The reason for the adjustment. | getReason(): ?string | setReason(?string reason): void |
| `replacesAdjustmentId` | `?string` | Required | The adjustment id this adjustment replaces. This adjustment will take the place of the replaced adjustment in plan version migrations. | getReplacesAdjustmentId(): ?string | setReplacesAdjustmentId(?string replacesAdjustmentId): void |
| `adjustmentType` | `string` | Required, Constant | **Value**: `'amount_discount'` | getAdjustmentType(): string | setAdjustmentType(string adjustmentType): void |
| `amountDiscount` | `string` | Required | The amount by which to discount the prices this adjustment applies to in a given billing period. | getAmountDiscount(): string | setAmountDiscount(string amountDiscount): void |
| `planPhaseOrder` | `?int` | Required | The plan phase in which this adjustment is active. | getPlanPhaseOrder(): ?int | setPlanPhaseOrder(?int planPhaseOrder): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PlanPhaseAmountDiscountAdjustmentBuilder;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;

$planPhaseAmountDiscountAdjustment = PlanPhaseAmountDiscountAdjustmentBuilder::init(
    'id0',
    false,
    [
        PriceFilterBuilder::init(
            Field::PRICING_UNIT_ID,
            Operator::INCLUDES,
            [
                'values0',
                'values9'
            ]
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    [
        'applies_to_price_ids8',
        'applies_to_price_ids9',
        'applies_to_price_ids0'
    ],
    'amount_discount4'
)
    ->reason('reason4')
    ->replacesAdjustmentId('replaces_adjustment_id0')
    ->planPhaseOrder(4)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

