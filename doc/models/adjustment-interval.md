
# Adjustment Interval

*This model accepts additional fields of type array.*

## Structure

`AdjustmentInterval`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `adjustment` | [PlanPhaseUsageDiscountAdjustment](../../doc/models/plan-phase-usage-discount-adjustment.md)\|[PlanPhaseAmountDiscountAdjustment](../../doc/models/plan-phase-amount-discount-adjustment.md)\|[PlanPhasePercentageDiscountAdjustment](../../doc/models/plan-phase-percentage-discount-adjustment.md)\|[PlanPhaseTieredPercentageDiscountAdjustment](../../doc/models/plan-phase-tiered-percentage-discount-adjustment.md)\|[PlanPhaseMinimumAdjustment](../../doc/models/plan-phase-minimum-adjustment.md)\|[PlanPhaseMaximumAdjustment](../../doc/models/plan-phase-maximum-adjustment.md) | Required | - | getAdjustment(): | setAdjustment( adjustment): void |
| `startDate` | `DateTime` | Required | The start date of the adjustment interval. | getStartDate(): \DateTime | setStartDate(\DateTime startDate): void |
| `endDate` | `?DateTime` | Required | The end date of the adjustment interval. | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `appliesToPriceIntervalIds` | `string[]` | Required | The price interval IDs that this adjustment applies to. | getAppliesToPriceIntervalIds(): array | setAppliesToPriceIntervalIds(array appliesToPriceIntervalIds): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AdjustmentIntervalBuilder;
use ApiReferenceLib\Models\Builders\PlanPhaseUsageDiscountAdjustmentBuilder;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Utils\DateTimeHelper;

$adjustmentInterval = AdjustmentIntervalBuilder::init(
    'id6',
    PlanPhaseUsageDiscountAdjustmentBuilder::init(
        'id2',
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
            'applies_to_price_ids0',
            'applies_to_price_ids1',
            'applies_to_price_ids2'
        ],
        88.68
    )
        ->reason('reason2')
        ->replacesAdjustmentId('replaces_adjustment_id2')
        ->planPhaseOrder(218)
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    [
        'applies_to_price_interval_ids0'
    ]
)
    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

