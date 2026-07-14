
# Monetary Percentage Discount Adjustment

*This model accepts additional fields of type array.*

## Structure

`MonetaryPercentageDiscountAdjustment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `isInvoiceLevel` | `bool` | Required | True for adjustments that apply to an entire invoice, false for adjustments that apply to only one price. | getIsInvoiceLevel(): bool | setIsInvoiceLevel(bool isInvoiceLevel): void |
| `filters` | [`PriceFilter[]`](../../doc/models/price-filter.md) | Required | The filters that determine which prices to apply this adjustment to. | getFilters(): array | setFilters(array filters): void |
| `appliesToPriceIds` | `string[]` | Required | The price IDs that this adjustment applies to. | getAppliesToPriceIds(): array | setAppliesToPriceIds(array appliesToPriceIds): void |
| `reason` | `?string` | Required | The reason for the adjustment. | getReason(): ?string | setReason(?string reason): void |
| `replacesAdjustmentId` | `?string` | Required | The adjustment id this adjustment replaces. This adjustment will take the place of the replaced adjustment in plan version migrations. | getReplacesAdjustmentId(): ?string | setReplacesAdjustmentId(?string replacesAdjustmentId): void |
| `adjustmentType` | `string` | Required, Constant | **Value**: `'percentage_discount'` | getAdjustmentType(): string | setAdjustmentType(string adjustmentType): void |
| `percentageDiscount` | `float` | Required | The percentage (as a value between 0 and 1) by which to discount the price intervals this adjustment applies to in a given billing period.<br><br>**Constraints**: `>= 0`, `<= 1` | getPercentageDiscount(): float | setPercentageDiscount(float percentageDiscount): void |
| `amount` | `string` | Required | The value applied by an adjustment. | getAmount(): string | setAmount(string amount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MonetaryPercentageDiscountAdjustmentBuilder;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;

$monetaryPercentageDiscountAdjustment = MonetaryPercentageDiscountAdjustmentBuilder::init(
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
        'applies_to_price_ids9'
    ],
    1,
    'amount2'
)
    ->reason('reason4')
    ->replacesAdjustmentId('replaces_adjustment_id0')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

