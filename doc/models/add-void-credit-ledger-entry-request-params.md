
# Add Void Credit Ledger Entry Request Params

*This model accepts additional fields of type array.*

## Structure

`AddVoidCreditLedgerEntryRequestParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `?array<string,string>` | Optional | User-specified key/value pairs for the resource. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): ?array | setMetadata(?array metadata): void |
| `currency` | `?string` | Optional | The currency or custom pricing unit to use for this ledger entry. If this is a real-world currency, it must match the customer's invoicing currency. | getCurrency(): ?string | setCurrency(?string currency): void |
| `description` | `?string` | Optional | Optional metadata that can be specified when adding ledger results via the API. For example, this can be used to note an increment refers to trial credits, or for noting corrections as a result of an incident, etc. | getDescription(): ?string | setDescription(?string description): void |
| `entryType` | `string` | Required, Constant | **Value**: `'void'` | getEntryType(): string | setEntryType(string entryType): void |
| `blockId` | `string` | Required | The ID of the block to void. | getBlockId(): string | setBlockId(string blockId): void |
| `voidReason` | [`?string(VoidReason)`](../../doc/models/void-reason.md) | Optional | Can only be specified when `entry_type=void`. The reason for the void. | getVoidReason(): ?string | setVoidReason(?string voidReason): void |
| `amount` | `float` | Required | The number of credits to effect. Note that this is required for increment, decrement, void, or undo operations. | getAmount(): float | setAmount(float amount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AddVoidCreditLedgerEntryRequestParamsBuilder;
use ApiReferenceLib\Models\VoidReason;
use ApiReferenceLib\ApiHelper;

$addVoidCreditLedgerEntryRequestParams = AddVoidCreditLedgerEntryRequestParamsBuilder::init(
    'block_id6',
    225.4
)
    ->metadata(
        [
            'key0' => 'metadata5',
            'key1' => 'metadata4'
        ]
    )
    ->currency('currency8')
    ->description('description8')
    ->voidReason(VoidReason::REFUND)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

