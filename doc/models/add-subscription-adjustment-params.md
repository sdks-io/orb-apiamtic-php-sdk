
# Add Subscription Adjustment Params

*This model accepts additional fields of type array.*

## Structure

`AddSubscriptionAdjustmentParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `adjustment` | [NewPercentageDiscount](../../doc/models/new-percentage-discount.md)\|[NewUsageDiscount](../../doc/models/new-usage-discount.md)\|[NewAmountDiscount](../../doc/models/new-amount-discount.md)\|[NewMinimum](../../doc/models/new-minimum.md)\|[NewMaximum](../../doc/models/new-maximum.md)\|[NewTieredPercentageDiscount](../../doc/models/new-tiered-percentage-discount.md) | Required | This is a container for one-of cases. | getAdjustment(): | setAdjustment( adjustment): void |
| `startDate` | `?DateTime` | Optional | The start date of the adjustment interval. This is the date that the adjustment will start affecting prices on the subscription. If null, the adjustment will start when the phase or subscription starts. | getStartDate(): ?\DateTime | setStartDate(?\DateTime startDate): void |
| `endDate` | `?DateTime` | Optional | The end date of the adjustment interval. This is the date that the adjustment will stop affecting prices on the subscription. | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `planPhaseOrder` | `?int` | Optional | The phase to add this adjustment to. | getPlanPhaseOrder(): ?int | setPlanPhaseOrder(?int planPhaseOrder): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AddSubscriptionAdjustmentParamsBuilder;
use ApiReferenceLib\Models\Builders\NewPercentageDiscountBuilder;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Utils\DateTimeHelper;

$addSubscriptionAdjustmentParams = AddSubscriptionAdjustmentParamsBuilder::init(
    NewPercentageDiscountBuilder::init(
        176.02
    )
        ->appliesToPriceIds(
            [
                'price_1',
                'price_2'
            ]
        )
        ->appliesToItemIds(
            [
                'item_1',
                'item_2'
            ]
        )
        ->appliesToAll(false)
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
                    ->build(),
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
        ->currency('[
  "USD",
  "JPY",
  "credits"
]')
        ->isInvoiceLevel(true)
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build()
)
    ->startDate(DateTimeHelper::fromRfc3339DateTime('2023-05-01T00:00:00Z'))
    ->endDate(DateTimeHelper::fromRfc3339DateTime('2023-07-10T00:00:00Z'))
    ->planPhaseOrder(174)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

