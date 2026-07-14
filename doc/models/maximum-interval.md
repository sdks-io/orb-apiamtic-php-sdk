
# Maximum Interval

*This model accepts additional fields of type array.*

## Structure

`MaximumInterval`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `startDate` | `DateTime` | Required | The start date of the maximum interval. | getStartDate(): \DateTime | setStartDate(\DateTime startDate): void |
| `endDate` | `?DateTime` | Required | The end date of the maximum interval. | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `filters` | [`PriceFilter[]`](../../doc/models/price-filter.md) | Required | The filters that determine which prices this maximum interval applies to. | getFilters(): array | setFilters(array filters): void |
| `appliesToPriceIntervalIds` | `string[]` | Required | The price interval ids that this maximum interval applies to. | getAppliesToPriceIntervalIds(): array | setAppliesToPriceIntervalIds(array appliesToPriceIntervalIds): void |
| `maximumAmount` | `string` | Required | The maximum amount to charge in a given billing period for the price intervals this transform applies to. | getMaximumAmount(): string | setMaximumAmount(string maximumAmount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MaximumIntervalBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;

$maximumInterval = MaximumIntervalBuilder::init(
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
        'applies_to_price_interval_ids6',
        'applies_to_price_interval_ids5',
        'applies_to_price_interval_ids4'
    ],
    'maximum_amount4'
)
    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

