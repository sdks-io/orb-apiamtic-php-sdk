
# Update Alert Request Params

## Structure

`UpdateAlertRequestParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `thresholds` | [`Threshold[]`](../../doc/models/threshold.md) | Required | The thresholds that define the values at which the alert will be triggered. | getThresholds(): array | setThresholds(array thresholds): void |
| `priceFilters` | [`?(PriceFilter[])`](../../doc/models/price-filter.md) | Optional | Replaces the price filters on a grouped cost alert; an empty list clears them. Only applicable to cost alerts with grouping_keys. Omit to leave unchanged. | getPriceFilters(): ?array | setPriceFilters(?array priceFilters): void |
| `thresholdOverrides` | [`?(ThresholdOverrideParams[])`](../../doc/models/threshold-override-params.md) | Optional | Replaces the per-group threshold overrides on a grouped cost alert; an empty list clears them. Only applicable to cost alerts with grouping_keys. Omit to leave unchanged. | getThresholdOverrides(): ?array | setThresholdOverrides(?array thresholdOverrides): void |

## Example

```php
use ApiReferenceLib\Models\Builders\UpdateAlertRequestParamsBuilder;
use ApiReferenceLib\Models\Builders\ThresholdBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\Models\Builders\ThresholdOverrideParamsBuilder;

$updateAlertRequestParams = UpdateAlertRequestParamsBuilder::init(
    [
        ThresholdBuilder::init(
            88.44
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->priceFilters(
        [
            PriceFilterBuilder::init(
                Field::PRICING_UNIT_ID,
                Operator::INCLUDES,
                [
                    'values0'
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->thresholdOverrides(
        [
            ThresholdOverrideParamsBuilder::init(
                [
                    'group_values1',
                    'group_values0'
                ],
                [
                    ThresholdBuilder::init(
                        88.44
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build(),
                    ThresholdBuilder::init(
                        88.44
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            ThresholdOverrideParamsBuilder::init(
                [
                    'group_values1',
                    'group_values0'
                ],
                [
                    ThresholdBuilder::init(
                        88.44
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build(),
                    ThresholdBuilder::init(
                        88.44
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            ThresholdOverrideParamsBuilder::init(
                [
                    'group_values1',
                    'group_values0'
                ],
                [
                    ThresholdBuilder::init(
                        88.44
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build(),
                    ThresholdBuilder::init(
                        88.44
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->build();
```

