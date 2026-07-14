
# Subscription Usage Request Params

## Structure

`SubscriptionUsageRequestParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `granularity` | [`?string(Granularity)`](../../doc/models/granularity.md) | Optional | This determines the windowing of usage reporting.<br><br>**Default**: `Granularity::DAY` | getGranularity(): ?string | setGranularity(?string granularity): void |
| `timeframeStart` | `?DateTime` | Optional | Usage returned is inclusive of `timeframe_start`. | getTimeframeStart(): ?\DateTime | setTimeframeStart(?\DateTime timeframeStart): void |
| `timeframeEnd` | `?DateTime` | Optional | Usage returned is exclusive of `timeframe_end`. | getTimeframeEnd(): ?\DateTime | setTimeframeEnd(?\DateTime timeframeEnd): void |
| `billableMetricId` | `?string` | Optional | When specified in conjunction with `group_by`, this parameter filters usage to a single billable metric. Note that both `group_by` and `billable_metric_id` must be specified together. | getBillableMetricId(): ?string | setBillableMetricId(?string billableMetricId): void |
| `groupBy` | `?string` | Optional | Groups per-price usage by the key provided. | getGroupBy(): ?string | setGroupBy(?string groupBy): void |
| `viewMode` | [`?string(ViewMode)`](../../doc/models/view-mode.md) | Optional | Controls whether Orb returns cumulative usage since the start of the billing period, or incremental day-by-day usage. If your customer has minimums or discounts, it's strongly recommended that you use the default cumulative behavior. | getViewMode(): ?string | setViewMode(?string viewMode): void |
| `firstDimensionKey` | `?string` | Optional | - | getFirstDimensionKey(): ?string | setFirstDimensionKey(?string firstDimensionKey): void |
| `firstDimensionValue` | `?string` | Optional | - | getFirstDimensionValue(): ?string | setFirstDimensionValue(?string firstDimensionValue): void |
| `secondDimensionKey` | `?string` | Optional | - | getSecondDimensionKey(): ?string | setSecondDimensionKey(?string secondDimensionKey): void |
| `secondDimensionValue` | `?string` | Optional | - | getSecondDimensionValue(): ?string | setSecondDimensionValue(?string secondDimensionValue): void |

## Example

```php
use ApiReferenceLib\Models\Builders\SubscriptionUsageRequestParamsBuilder;
use ApiReferenceLib\Models\Granularity;
use ApiReferenceLib\Utils\DateTimeHelper;

$subscriptionUsageRequestParams = SubscriptionUsageRequestParamsBuilder::init()
    ->granularity(Granularity::DAY)
    ->timeframeStart(DateTimeHelper::fromRfc3339DateTime('2022-02-01T05:00:00Z'))
    ->timeframeEnd(DateTimeHelper::fromRfc3339DateTime('2022-03-01T05:00:00Z'))
    ->billableMetricId('billable_metric_id0')
    ->groupBy('group_by0')
    ->build();
```

