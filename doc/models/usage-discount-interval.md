
# Usage Discount Interval

*This model accepts additional fields of type array.*

## Structure

`UsageDiscountInterval`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `discountType` | `string` | Required, Constant | **Value**: `'usage'` | getDiscountType(): string | setDiscountType(string discountType): void |
| `usageDiscount` | `float` | Required | Only available if discount_type is `usage`. Number of usage units that this discount is for | getUsageDiscount(): float | setUsageDiscount(float usageDiscount): void |
| `startDate` | `DateTime` | Required | The start date of the discount interval. | getStartDate(): \DateTime | setStartDate(\DateTime startDate): void |
| `endDate` | `?DateTime` | Required | The end date of the discount interval. | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `filters` | [`PriceFilter[]`](../../doc/models/price-filter.md) | Required | The filters that determine which prices this discount interval applies to. | getFilters(): array | setFilters(array filters): void |
| `appliesToPriceIntervalIds` | `string[]` | Required | The price interval ids that this discount interval applies to. | getAppliesToPriceIntervalIds(): array | setAppliesToPriceIntervalIds(array appliesToPriceIntervalIds): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\UsageDiscountIntervalBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;

$usageDiscountInterval = UsageDiscountIntervalBuilder::init(
    16.86,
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
        'applies_to_price_interval_ids4',
        'applies_to_price_interval_ids3'
    ]
)
    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

