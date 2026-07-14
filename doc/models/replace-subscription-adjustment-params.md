
# Replace Subscription Adjustment Params

*This model accepts additional fields of type array.*

## Structure

`ReplaceSubscriptionAdjustmentParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `adjustment` | [New[PercentageDiscount](../../doc/models/percentage-discount.md)]($m/New[PercentageDiscount](../../doc/models/percentage-discount.md))\|[NewUsageDiscount](../../doc/models/new-usage-discount.md)\|[New[AmountDiscount](../../doc/models/amount-discount.md)]($m/New[AmountDiscount](../../doc/models/amount-discount.md))\|[NewMinimum](../../doc/models/new-minimum.md)\|[NewMaximum](../../doc/models/new-maximum.md)\|[NewTiered[PercentageDiscount](../../doc/models/percentage-discount.md)]($m/NewTiered[PercentageDiscount](../../doc/models/percentage-discount.md)) | Required | This is a container for one-of cases. | getAdjustment(): | setAdjustment( adjustment): void |
| `replacesAdjustmentId` | `string` | Required | The id of the adjustment on the plan to replace in the subscription. | getReplacesAdjustmentId(): string | setReplacesAdjustmentId(string replacesAdjustmentId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ReplaceSubscriptionAdjustmentParamsBuilder;
use ApiReferenceLib\Models\Builders\NewPercentageDiscountBuilder;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;

$replaceSubscriptionAdjustmentParams = ReplaceSubscriptionAdjustmentParamsBuilder::init(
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
        ->build(),
    'replaces_adjustment_id6'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

