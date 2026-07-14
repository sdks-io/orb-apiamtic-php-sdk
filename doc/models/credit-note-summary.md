
# Credit Note Summary

*This model accepts additional fields of type array.*

## Structure

`CreditNoteSummary`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `creditNoteNumber` | `string` | Required | - | getCreditNoteNumber(): string | setCreditNoteNumber(string creditNoteNumber): void |
| `reason` | `string` | Required | - | getReason(): string | setReason(string reason): void |
| `total` | `string` | Required | - | getTotal(): string | setTotal(string total): void |
| `voidedAt` | `?DateTime` | Required | If the credit note has a status of `void`, this gives a timestamp when the credit note was voided. | getVoidedAt(): ?\DateTime | setVoidedAt(?\DateTime voidedAt): void |
| `type` | `string` | Required | - | getType(): string | setType(string type): void |
| `memo` | `?string` | Required | An optional memo supplied on the credit note. | getMemo(): ?string | setMemo(?string memo): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CreditNoteSummaryBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$creditNoteSummary = CreditNoteSummaryBuilder::init(
    'id4',
    'credit_note_number2',
    'reason0',
    'total6',
    'type6'
)
    ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2022-05-01T07:01:31+00:00'))
    ->memo('memo8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

