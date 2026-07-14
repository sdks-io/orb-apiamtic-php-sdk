
# Void Initiated Ledger Entry

*This model accepts additional fields of type array.*

## Structure

`VoidInitiatedLedgerEntry`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `array<string,string>` | Required | User specified key-value pairs for the resource. If not present, this defaults to an empty dictionary. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): array | setMetadata(array metadata): void |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `ledgerSequenceNumber` | `int` | Required | - | getLedgerSequenceNumber(): int | setLedgerSequenceNumber(int ledgerSequenceNumber): void |
| `entryStatus` | [`string(EntryStatus)`](../../doc/models/entry-status.md) | Required | - | getEntryStatus(): string | setEntryStatus(string entryStatus): void |
| `customer` | [`CustomerMinified`](../../doc/models/customer-minified.md) | Required | - | getCustomer(): CustomerMinified | setCustomer(CustomerMinified customer): void |
| `startingBalance` | `float` | Required | - | getStartingBalance(): float | setStartingBalance(float startingBalance): void |
| `endingBalance` | `float` | Required | - | getEndingBalance(): float | setEndingBalance(float endingBalance): void |
| `amount` | `float` | Required | - | getAmount(): float | setAmount(float amount): void |
| `currency` | `string` | Required | - | getCurrency(): string | setCurrency(string currency): void |
| `createdAt` | `DateTime` | Required | - | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `description` | `?string` | Required | - | getDescription(): ?string | setDescription(?string description): void |
| `creditBlock` | [`AffectedBlock`](../../doc/models/affected-block.md) | Required | - | getCreditBlock(): AffectedBlock | setCreditBlock(AffectedBlock creditBlock): void |
| `entryType` | `string` | Required, Constant | **Value**: `'void_initiated'` | getEntryType(): string | setEntryType(string entryType): void |
| `newBlockExpiryDate` | `DateTime` | Required | - | getNewBlockExpiryDate(): \DateTime | setNewBlockExpiryDate(\DateTime newBlockExpiryDate): void |
| `voidReason` | `?string` | Required | - | getVoidReason(): ?string | setVoidReason(?string voidReason): void |
| `voidAmount` | `float` | Required | - | getVoidAmount(): float | setVoidAmount(float voidAmount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\VoidInitiatedLedgerEntryBuilder;
use ApiReferenceLib\Models\EntryStatus;
use ApiReferenceLib\Models\Builders\CustomerMinifiedBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\AffectedBlockBuilder;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;

$voidInitiatedLedgerEntry = VoidInitiatedLedgerEntryBuilder::init(
    [
        'key0' => 'metadata7'
    ],
    'id6',
    76,
    EntryStatus::COMMITTED,
    CustomerMinifiedBuilder::init(
        'id0'
    )
        ->externalCustomerId('external_customer_id6')
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    73.82,
    17.52,
    16.02,
    'currency4',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    AffectedBlockBuilder::init(
        'id0',
        [
            PriceFilterBuilder::init(
                Field::PRICING_UNIT_ID,
                Operator::INCLUDES,
                [
                    'values0',
                    'values9'
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
        ->expiryDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
        ->perUnitCostBasis('per_unit_cost_basis0')
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    59.8
)
    ->description('description4')
    ->voidReason('void_reason8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

