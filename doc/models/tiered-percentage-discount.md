
# Tiered Percentage Discount

*This model accepts additional fields of type array.*

## Structure

`TieredPercentageDiscount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `discountType` | `string` | Required, Constant | **Value**: `'tiered_percentage'` | getDiscountType(): string | setDiscountType(string discountType): void |
| `appliesToPriceIds` | `?(string[])` | Optional | List of price_ids that this discount applies to. For plan/plan phase discounts, this can be a subset of prices. | getAppliesToPriceIds(): ?array | setAppliesToPriceIds(?array appliesToPriceIds): void |
| `filters` | [`?(PriceFilter[])`](../../doc/models/price-filter.md) | Optional | The filters that determine which prices to apply this discount to. | getFilters(): ?array | setFilters(?array filters): void |
| `reason` | `?string` | Optional | - | getReason(): ?string | setReason(?string reason): void |
| `tiers` | [`PercentageTier[]`](../../doc/models/percentage-tier.md) | Required | Only available if discount_type is `tiered_percentage`. The ordered, contiguous bands of cumulative eligible spend, each discounted at its own percentage (progressive fill-a-tier). | getTiers(): array | setTiers(array tiers): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TieredPercentageDiscountBuilder;
use ApiReferenceLib\Models\Builders\PercentageTierBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;

$tieredPercentageDiscount = TieredPercentageDiscountBuilder::init(
    [
        PercentageTierBuilder::init(
            126.76,
            1
        )
            ->upperBound(84.82)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->appliesToPriceIds(
        [
            'h74gfhdjvn7ujokd',
            '7hfgtgjnbvc3ujkl'
        ]
    )
    ->filters(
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
        ]
    )
    ->reason('reason4')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

