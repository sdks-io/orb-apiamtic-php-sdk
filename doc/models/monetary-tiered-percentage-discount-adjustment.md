
# Monetary Tiered Percentage Discount Adjustment

*This model accepts additional fields of type array.*

## Structure

`MonetaryTieredPercentageDiscountAdjustment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `isInvoiceLevel` | `bool` | Required | True for adjustments that apply to an entire invoice, false for adjustments that apply to only one price. | getIsInvoiceLevel(): bool | setIsInvoiceLevel(bool isInvoiceLevel): void |
| `filters` | [`PriceFilter[]`](../../doc/models/price-filter.md) | Required | The filters that determine which prices to apply this adjustment to. | getFilters(): array | setFilters(array filters): void |
| `appliesToPriceIds` | `string[]` | Required | The price IDs that this adjustment applies to. | getAppliesToPriceIds(): array | setAppliesToPriceIds(array appliesToPriceIds): void |
| `reason` | `?string` | Required | The reason for the adjustment. | getReason(): ?string | setReason(?string reason): void |
| `replacesAdjustmentId` | `?string` | Required | The adjustment id this adjustment replaces. This adjustment will take the place of the replaced adjustment in plan version migrations. | getReplacesAdjustmentId(): ?string | setReplacesAdjustmentId(?string replacesAdjustmentId): void |
| `adjustmentType` | `string` | Required, Constant | **Value**: `'tiered_percentage_discount'` | getAdjustmentType(): string | setAdjustmentType(string adjustmentType): void |
| `tiers` | [`PercentageTier[]`](../../doc/models/percentage-tier.md) | Required | The ordered, contiguous bands of cumulative eligible spend, each discounted at its own percentage (progressive fill-a-tier), applied to the prices this adjustment covers in a given billing period. | getTiers(): array | setTiers(array tiers): void |
| `amount` | `string` | Required | The value applied by an adjustment. | getAmount(): string | setAmount(string amount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MonetaryTieredPercentageDiscountAdjustmentBuilder;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\PercentageTierBuilder;

$monetaryTieredPercentageDiscountAdjustment = MonetaryTieredPercentageDiscountAdjustmentBuilder::init(
    'id8',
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
        'applies_to_price_ids6',
        'applies_to_price_ids7',
        'applies_to_price_ids8'
    ],
    [
        PercentageTierBuilder::init(
            126.76,
            1
        )
            ->upperBound(84.82)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    'amount0'
)
    ->reason('reason4')
    ->replacesAdjustmentId('replaces_adjustment_id8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

