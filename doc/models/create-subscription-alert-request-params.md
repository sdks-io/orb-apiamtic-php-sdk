
# Create Subscription Alert Request Params

## Structure

`CreateSubscriptionAlertRequestParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `thresholds` | [`Threshold[]`](../../doc/models/threshold.md) | Required | The thresholds that define the values at which the alert will be triggered. | getThresholds(): array | setThresholds(array thresholds): void |
| `type` | [`string(Type7)`](../../doc/models/type-7.md) | Required | The type of alert to create. This must be a valid alert type. | getType(): string | setType(string type): void |
| `metricId` | `?string` | Optional | The metric to track usage for. | getMetricId(): ?string | setMetricId(?string metricId): void |
| `groupingKeys` | `?(string[])` | Optional | The property keys to group cost alerts by. Only applicable for cost_exceeded alerts. | getGroupingKeys(): ?array | setGroupingKeys(?array groupingKeys): void |
| `currency` | `?string` | Optional | The case sensitive currency or custom pricing unit to use for grouped cost alerts. Required when grouping_keys is set. | getCurrency(): ?string | setCurrency(?string currency): void |
| `priceFilters` | [`?(PriceFilter[])`](../../doc/models/price-filter.md) | Optional | Filters to scope which prices are included in grouped cost alert evaluation. Supports filtering by price_id, item_id, or price_type with includes/excludes operators. Only applicable when grouping_keys is set. | getPriceFilters(): ?array | setPriceFilters(?array priceFilters): void |
| `thresholdOverrides` | [`?(ThresholdOverrideParams[])`](../../doc/models/threshold-override-params.md) | Optional | Per-group threshold overrides. Each override maps a specific combination of grouping_keys values to a list of thresholds that fully replaces the default thresholds for that group. An empty thresholds list silences the group. Groups without an override use the default thresholds. Only applicable when grouping_keys is set. | getThresholdOverrides(): ?array | setThresholdOverrides(?array thresholdOverrides): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CreateSubscriptionAlertRequestParamsBuilder;
use ApiReferenceLib\Models\Builders\ThresholdBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Type7;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\Models\Builders\ThresholdOverrideParamsBuilder;

$createSubscriptionAlertRequestParams = CreateSubscriptionAlertRequestParamsBuilder::init(
    [
        ThresholdBuilder::init(
            88.44
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    Type7::USAGE_EXCEEDED
)
    ->metricId('metric_id2')
    ->groupingKeys(
        [
            'grouping_keys5',
            'grouping_keys6'
        ]
    )
    ->currency('currency8')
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
                ->build(),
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
                ->build()
        ]
    )
    ->build();
```

