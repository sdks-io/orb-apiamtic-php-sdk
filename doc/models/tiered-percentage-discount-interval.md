
# Tiered Percentage Discount Interval

*This model accepts additional fields of type array.*

## Structure

`TieredPercentageDiscountInterval`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `discountType` | `string` | Required, Constant | **Value**: `'tiered_percentage'` | getDiscountType(): string | setDiscountType(string discountType): void |
| `tiers` | [`PercentageTier[]`](../../doc/models/percentage-tier.md) | Required | Only available if discount_type is `tiered_percentage`. The ordered, contiguous bands of cumulative eligible spend, each discounted at its own percentage. | getTiers(): array | setTiers(array tiers): void |
| `startDate` | `DateTime` | Required | The start date of the discount interval. | getStartDate(): \DateTime | setStartDate(\DateTime startDate): void |
| `endDate` | `?DateTime` | Required | The end date of the discount interval. | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `filters` | [`PriceFilter[]`](../../doc/models/price-filter.md) | Required | The filters that determine which prices this discount interval applies to. | getFilters(): array | setFilters(array filters): void |
| `appliesToPriceIntervalIds` | `string[]` | Required | The price interval ids that this discount interval applies to. | getAppliesToPriceIntervalIds(): array | setAppliesToPriceIntervalIds(array appliesToPriceIntervalIds): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TieredPercentageDiscountIntervalBuilder;
use ApiReferenceLib\Models\Builders\PercentageTierBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;

$tieredPercentageDiscountInterval = TieredPercentageDiscountIntervalBuilder::init(
    [
        PercentageTierBuilder::init(
            126.76,
            1
        )
            ->upperBound(84.82)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
        'applies_to_price_interval_ids2'
    ]
)
    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

