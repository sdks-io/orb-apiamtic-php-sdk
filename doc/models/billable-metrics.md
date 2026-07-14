
# Billable Metrics

*This model accepts additional fields of type array.*

## Structure

`BillableMetrics`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`BillableMetric[]`](../../doc/models/billable-metric.md) | Required | - | getData(): array | setData(array data): void |
| `paginationMetadata` | [`PaginationMetadata`](../../doc/models/pagination-metadata.md) | Required | - | getPaginationMetadata(): PaginationMetadata | setPaginationMetadata(PaginationMetadata paginationMetadata): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\BillableMetricsBuilder;
use ApiReferenceLib\Models\Builders\BillableMetricBuilder;
use ApiReferenceLib\Models\Status;
use ApiReferenceLib\Models\Builders\ItemBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\ItemExternalConnectionBuilder;
use ApiReferenceLib\Models\ExternalConnectionName;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\PaginationMetadataBuilder;

$billableMetrics = BillableMetricsBuilder::init(
    [
        BillableMetricBuilder::init(
            [
                'key0' => 'metadata7',
                'key1' => 'metadata6'
            ],
            'id0',
            'name0',
            Status::ARCHIVED,
            ItemBuilder::init(
                [
                    'key0' => 'metadata9',
                    'key1' => 'metadata8'
                ],
                'id2',
                'name2',
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                [
                    ItemExternalConnectionBuilder::init(
                        ExternalConnectionName::QUICKBOOKS,
                        'external_entity_id6'
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->archivedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        )
            ->description('description0')
            ->parameterDefinitions(
                [
                    ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'),
                    ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'),
                    ApiHelper::deserialize('{"key1":"val1","key2":"val2"}')
                ]
            )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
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

