
# Grouped Subscription Usage

*This model accepts additional fields of type array.*

## Structure

`GroupedSubscriptionUsage`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`GroupedSubscriptionUsageRecord[]`](../../doc/models/grouped-subscription-usage-record.md) | Required | - | getData(): array | setData(array data): void |
| `paginationMetadata` | [`?PaginationMetadata`](../../doc/models/pagination-metadata.md) | Optional | - | getPaginationMetadata(): ?PaginationMetadata | setPaginationMetadata(?PaginationMetadata paginationMetadata): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\GroupedSubscriptionUsageBuilder;
use ApiReferenceLib\Models\Builders\GroupedSubscriptionUsageRecordBuilder;
use ApiReferenceLib\Models\Builders\UsageBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\BillableMetricSimpleBuilder;
use ApiReferenceLib\Models\Builders\MetricGroupBuilder;
use ApiReferenceLib\Models\ViewMode;
use ApiReferenceLib\Models\Builders\PaginationMetadataBuilder;

$groupedSubscriptionUsage = GroupedSubscriptionUsageBuilder::init(
    [
        GroupedSubscriptionUsageRecordBuilder::init(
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
            ->build()
    ]
)
    ->paginationMetadata(
        PaginationMetadataBuilder::init(
            false
        )
            ->nextCursor('next_cursor2')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

