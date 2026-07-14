
# Add Plan Adjustment Params

## Structure

`AddPlanAdjustmentParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `adjustment` | [NewPercentageDiscount](../../doc/models/new-percentage-discount.md)\|[NewUsageDiscount](../../doc/models/new-usage-discount.md)\|[NewAmountDiscount](../../doc/models/new-amount-discount.md)\|[NewMinimum](../../doc/models/new-minimum.md)\|[NewMaximum](../../doc/models/new-maximum.md)\|[NewTieredPercentageDiscount](../../doc/models/new-tiered-percentage-discount.md) | Required | This is a container for one-of cases. | getAdjustment(): | setAdjustment( adjustment): void |
| `planPhaseOrder` | `?int` | Optional | The phase to add this adjustment to. | getPlanPhaseOrder(): ?int | setPlanPhaseOrder(?int planPhaseOrder): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AddPlanAdjustmentParamsBuilder;
use ApiReferenceLib\Models\Builders\NewPercentageDiscountBuilder;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;

$addPlanAdjustmentParams = AddPlanAdjustmentParamsBuilder::init(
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
    ->planPhaseOrder(146)
    ->build();
```

