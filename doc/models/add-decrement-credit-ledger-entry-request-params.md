
# Add Decrement Credit Ledger Entry Request Params

*This model accepts additional fields of type array.*

## Structure

`AddDecrementCreditLedgerEntryRequestParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `?array<string,string>` | Optional | User-specified key/value pairs for the resource. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): ?array | setMetadata(?array metadata): void |
| `currency` | `?string` | Optional | The currency or custom pricing unit to use for this ledger entry. If this is a real-world currency, it must match the customer's invoicing currency. | getCurrency(): ?string | setCurrency(?string currency): void |
| `description` | `?string` | Optional | Optional metadata that can be specified when adding ledger results via the API. For example, this can be used to note an increment refers to trial credits, or for noting corrections as a result of an incident, etc. | getDescription(): ?string | setDescription(?string description): void |
| `entryType` | `string` | Required, Constant | **Value**: `'decrement'` | getEntryType(): string | setEntryType(string entryType): void |
| `amount` | `float` | Required | The number of credits to effect. Note that this is required for increment, decrement, void, or undo operations. | getAmount(): float | setAmount(float amount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AddDecrementCreditLedgerEntryRequestParamsBuilder;
use ApiReferenceLib\ApiHelper;

$addDecrementCreditLedgerEntryRequestParams = AddDecrementCreditLedgerEntryRequestParamsBuilder::init(
    190.72
)
    ->metadata(
        [
            'key0' => 'metadata3',
            'key1' => 'metadata4',
            'key2' => 'metadata5'
        ]
    )
    ->currency('currency0')
    ->description('description0')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

