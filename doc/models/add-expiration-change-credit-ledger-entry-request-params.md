
# Add Expiration Change Credit Ledger Entry Request Params

*This model accepts additional fields of type array.*

## Structure

`AddExpirationChangeCreditLedgerEntryRequestParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `?array<string,string>` | Optional | User-specified key/value pairs for the resource. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): ?array | setMetadata(?array metadata): void |
| `currency` | `?string` | Optional | The currency or custom pricing unit to use for this ledger entry. If this is a real-world currency, it must match the customer's invoicing currency. | getCurrency(): ?string | setCurrency(?string currency): void |
| `description` | `?string` | Optional | Optional metadata that can be specified when adding ledger results via the API. For example, this can be used to note an increment refers to trial credits, or for noting corrections as a result of an incident, etc. | getDescription(): ?string | setDescription(?string description): void |
| `entryType` | `string` | Required, Constant | **Value**: `'expiration_change'` | getEntryType(): string | setEntryType(string entryType): void |
| `amount` | `?float` | Optional | The number of credits to effect. Note that this is required for increment, decrement, void, or undo operations. | getAmount(): ?float | setAmount(?float amount): void |
| `expiryDate` | DateTime\|null | Optional | This is a container for one-of cases. | getExpiryDate(): ?\DateTime | setExpiryDate(?\DateTime expiryDate): void |
| `blockId` | `?string` | Optional | The ID of the block affected by an expiration_change, used to differentiate between multiple blocks with the same `expiry_date`. | getBlockId(): ?string | setBlockId(?string blockId): void |
| `targetExpiryDate` | `DateTime` | Required | A date (specified in YYYY-MM-DD format) used for expiration change, denoting when credits transferred (as part of a partial block expiration) should expire. This date must be on or after the effective date of the credit block. | getTargetExpiryDate(): \DateTime | setTargetExpiryDate(\DateTime targetExpiryDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AddExpirationChangeCreditLedgerEntryRequestParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$addExpirationChangeCreditLedgerEntryRequestParams = AddExpirationChangeCreditLedgerEntryRequestParamsBuilder::init(
    DateTimeHelper::fromSimpleDateRequired('2016-03-13')
)
    ->metadata(
        [
            'key0' => 'metadata9',
            'key1' => 'metadata8'
        ]
    )
    ->currency('currency2')
    ->description('description2')
    ->amount(159.94)
    ->expiryDate(
        DateTimeHelper::fromSimpleDateRequired('2016-03-13')
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

