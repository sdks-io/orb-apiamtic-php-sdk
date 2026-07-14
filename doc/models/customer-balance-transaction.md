
# Customer Balance Transaction

*This model accepts additional fields of type array.*

## Structure

`CustomerBalanceTransaction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | A unique id for this transaction. | getId(): string | setId(string id): void |
| `createdAt` | `DateTime` | Required | The creation time of this transaction. | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `startingBalance` | `string` | Required | The original value of the customer's balance prior to the transaction, in the customer's currency. | getStartingBalance(): string | setStartingBalance(string startingBalance): void |
| `endingBalance` | `string` | Required | The new value of the customer's balance prior to the transaction, in the customer's currency. | getEndingBalance(): string | setEndingBalance(string endingBalance): void |
| `amount` | `string` | Required | The value of the amount changed in the transaction. | getAmount(): string | setAmount(string amount): void |
| `action` | [`string(Action)`](../../doc/models/action.md) | Required | - | getAction(): string | setAction(string action): void |
| `description` | `?string` | Required | An optional description provided for manual customer balance adjustments. | getDescription(): ?string | setDescription(?string description): void |
| `invoice` | [`?InvoiceTiny`](../../doc/models/invoice-tiny.md) | Required | - | getInvoice(): ?InvoiceTiny | setInvoice(?InvoiceTiny invoice): void |
| `type` | [`string(Type4)`](../../doc/models/type-4.md) | Required | - | getType(): string | setType(string type): void |
| `creditNote` | [`?CreditNoteTiny`](../../doc/models/credit-note-tiny.md) | Required | - | getCreditNote(): ?CreditNoteTiny | setCreditNote(?CreditNoteTiny creditNote): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CustomerBalanceTransactionBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Action;
use ApiReferenceLib\Models\Type4;
use ApiReferenceLib\Models\Builders\InvoiceTinyBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\CreditNoteTinyBuilder;

$customerBalanceTransaction = CustomerBalanceTransactionBuilder::init(
    'cgZa3SXcsPTVyC4Y',
    DateTimeHelper::fromRfc3339DateTimeRequired('2022-05-01T07:01:31+00:00'),
    '33.00',
    '22.00',
    '11.00',
    Action::PRORATED_REFUND,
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
    ->build();
```

