
# Customer Balance Transactions

*This model accepts additional fields of type array.*

## Structure

`CustomerBalanceTransactions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`CustomerBalanceTransaction[]`](../../doc/models/customer-balance-transaction.md) | Required | - | getData(): array | setData(array data): void |
| `paginationMetadata` | [`PaginationMetadata`](../../doc/models/pagination-metadata.md) | Required | - | getPaginationMetadata(): PaginationMetadata | setPaginationMetadata(PaginationMetadata paginationMetadata): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CustomerBalanceTransactionsBuilder;
use ApiReferenceLib\Models\Builders\CustomerBalanceTransactionBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Action;
use ApiReferenceLib\Models\Type4;
use ApiReferenceLib\Models\Builders\InvoiceTinyBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\CreditNoteTinyBuilder;
use ApiReferenceLib\Models\Builders\PaginationMetadataBuilder;

$customerBalanceTransactions = CustomerBalanceTransactionsBuilder::init(
    [
        CustomerBalanceTransactionBuilder::init(
            'cgZa3SXcsPTVyC4Y',
            DateTimeHelper::fromRfc3339DateTimeRequired('2022-05-01T07:01:31+00:00'),
            '33.00',
            '22.00',
            '11.00',
            Action::EXTERNAL_PAYMENT,
            Type4::INCREMENT
        )
            ->description('An optional description')
            ->invoice(
                InvoiceTinyBuilder::init(
                    'gXcsPTVyC4YZa3Sc'
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->creditNote(
                CreditNoteTinyBuilder::init(
                    'id0'
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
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

