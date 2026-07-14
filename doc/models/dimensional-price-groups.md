
# Dimensional Price Groups

*This model accepts additional fields of type array.*

## Structure

`DimensionalPriceGroups`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`DimensionalPriceGroup[]`](../../doc/models/dimensional-price-group.md) | Required | - | getData(): array | setData(array data): void |
| `paginationMetadata` | [`PaginationMetadata`](../../doc/models/pagination-metadata.md) | Required | - | getPaginationMetadata(): PaginationMetadata | setPaginationMetadata(PaginationMetadata paginationMetadata): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\DimensionalPriceGroupsBuilder;
use ApiReferenceLib\Models\Builders\DimensionalPriceGroupBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\PaginationMetadataBuilder;

$dimensionalPriceGroups = DimensionalPriceGroupsBuilder::init(
    [
        DimensionalPriceGroupBuilder::init(
            [
                'key0' => 'metadata7',
                'key1' => 'metadata6'
            ],
            'id0',
            'name0',
            [
                'region',
                'instance_type'
            ],
            'billable_metric_id0'
        )
            ->externalDimensionalPriceGroupId('my_dimensional_price_group_id')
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

