
# Grouped Subscription Usage Record

*This model accepts additional fields of type array.*

## Structure

`GroupedSubscriptionUsageRecord`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `usage` | [`Usage[]`](../../doc/models/usage.md) | Required | - | getUsage(): array | setUsage(array usage): void |
| `billableMetric` | [`BillableMetricSimple`](../../doc/models/billable-metric-simple.md) | Required | - | getBillableMetric(): BillableMetricSimple | setBillableMetric(BillableMetricSimple billableMetric): void |
| `metricGroup` | [`MetricGroup`](../../doc/models/metric-group.md) | Required | - | getMetricGroup(): MetricGroup | setMetricGroup(MetricGroup metricGroup): void |
| `viewMode` | [`string(ViewMode)`](../../doc/models/view-mode.md) | Required | - | getViewMode(): string | setViewMode(string viewMode): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\GroupedSubscriptionUsageRecordBuilder;
use ApiReferenceLib\Models\Builders\UsageBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\BillableMetricSimpleBuilder;
use ApiReferenceLib\Models\Builders\MetricGroupBuilder;
use ApiReferenceLib\Models\ViewMode;

$groupedSubscriptionUsageRecord = GroupedSubscriptionUsageRecordBuilder::init(
    [
        UsageBuilder::init(
            162.34,
            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    BillableMetricSimpleBuilder::init(
        'id8',
        'name8'
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    MetricGroupBuilder::init(
        'property_key2',
        'property_value6'
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    ViewMode::PERIODIC
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

