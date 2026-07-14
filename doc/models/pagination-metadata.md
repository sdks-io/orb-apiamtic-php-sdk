
# Pagination Metadata

*This model accepts additional fields of type array.*

## Structure

`PaginationMetadata`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `hasMore` | `bool` | Required | - | getHasMore(): bool | setHasMore(bool hasMore): void |
| `nextCursor` | `?string` | Required | - | getNextCursor(): ?string | setNextCursor(?string nextCursor): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PaginationMetadataBuilder;
use ApiReferenceLib\ApiHelper;

$paginationMetadata = PaginationMetadataBuilder::init(
    false
)
    ->nextCursor('next_cursor4')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

