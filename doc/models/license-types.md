
# License Types

*This model accepts additional fields of type array.*

## Structure

`LicenseTypes`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`LicenseType[]`](../../doc/models/license-type.md) | Required | - | getData(): array | setData(array data): void |
| `paginationMetadata` | [`PaginationMetadata`](../../doc/models/pagination-metadata.md) | Required | - | getPaginationMetadata(): PaginationMetadata | setPaginationMetadata(PaginationMetadata paginationMetadata): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\LicenseTypesBuilder;
use ApiReferenceLib\Models\Builders\LicenseTypeBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\PaginationMetadataBuilder;

$licenseTypes = LicenseTypesBuilder::init(
    [
        LicenseTypeBuilder::init(
            'id0',
            'name0',
            'grouping_key2'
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

