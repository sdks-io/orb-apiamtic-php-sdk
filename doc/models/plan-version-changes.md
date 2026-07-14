
# Plan Version Changes

*This model accepts additional fields of type array.*

## Structure

`PlanVersionChanges`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`PlanVersionChange[]`](../../doc/models/plan-version-change.md) | Required | - | getData(): array | setData(array data): void |
| `paginationMetadata` | [`PaginationMetadata`](../../doc/models/pagination-metadata.md) | Required | - | getPaginationMetadata(): PaginationMetadata | setPaginationMetadata(PaginationMetadata paginationMetadata): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PlanVersionChangesBuilder;
use ApiReferenceLib\Models\Builders\PlanVersionChangeBuilder;
use ApiReferenceLib\Models\Status18;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\PaginationMetadataBuilder;

$planVersionChanges = PlanVersionChangesBuilder::init(
    [
        PlanVersionChangeBuilder::init(
            'id0',
            'plan_id2',
            Status18::COMPLETED
        )
            ->effectiveTime(
                DateTimeHelper::fromSimpleDateRequired('2016-03-13')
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

