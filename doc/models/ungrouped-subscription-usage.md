
# Ungrouped Subscription Usage

*This model accepts additional fields of type array.*

## Structure

`UngroupedSubscriptionUsage`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`UngroupedSubscriptionUsageRecord[]`](../../doc/models/ungrouped-subscription-usage-record.md) | Required | - | getData(): array | setData(array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\UngroupedSubscriptionUsageBuilder;
use ApiReferenceLib\Models\Builders\UngroupedSubscriptionUsageRecordBuilder;
use ApiReferenceLib\Models\Builders\UsageBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\BillableMetricSimpleBuilder;
use ApiReferenceLib\Models\ViewMode;

$ungroupedSubscriptionUsage = UngroupedSubscriptionUsageBuilder::init(
    [
        UngroupedSubscriptionUsageRecordBuilder::init(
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
            ViewMode::PERIODIC
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

