
# Top Ups

*This model accepts additional fields of type array.*

## Structure

`TopUps`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`TopUp[]`](../../doc/models/top-up.md) | Required | - | getData(): array | setData(array data): void |
| `paginationMetadata` | [`PaginationMetadata`](../../doc/models/pagination-metadata.md) | Required | - | getPaginationMetadata(): PaginationMetadata | setPaginationMetadata(PaginationMetadata paginationMetadata): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TopUpsBuilder;
use ApiReferenceLib\Models\Builders\TopUpBuilder;
use ApiReferenceLib\Models\Builders\TopUpInvoiceSettings2Builder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\ExpiresAfterUnit;
use ApiReferenceLib\Models\Builders\PaginationMetadataBuilder;

$topUps = TopUpsBuilder::init(
    [
        TopUpBuilder::init(
            'id0',
            'currency0',
            'threshold8',
            'amount2',
            'per_unit_cost_basis0',
            TopUpInvoiceSettings2Builder::init(
                false,
                26
            )
                ->memo('memo8')
                ->requireSuccessfulPayment(false)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        )
            ->expiresAfter(144)
            ->expiresAfterUnit(ExpiresAfterUnit::DAY)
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

