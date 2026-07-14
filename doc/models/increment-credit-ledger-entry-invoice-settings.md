
# Increment Credit Ledger Entry Invoice Settings

*This model accepts additional fields of type array.*

## Structure

`IncrementCreditLedgerEntryInvoiceSettings`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `autoCollection` | `bool` | Required | Whether the credits purchase invoice should auto collect with the customer's saved payment method. | getAutoCollection(): bool | setAutoCollection(bool autoCollection): void |
| `netTerms` | `?int` | Optional | The net terms determines the due date of the invoice. Due date is calculated based on the invoice or issuance date, depending on the account's configured due date calculation method. A value of '0' here represents that the invoice is due on issue, whereas a value of '30' represents that the customer has 30 days to pay the invoice. You must set either `net_terms` or `custom_due_date`, but not both. | getNetTerms(): ?int | setNetTerms(?int netTerms): void |
| `memo` | `?string` | Optional | An optional memo to display on the invoice. | getMemo(): ?string | setMemo(?string memo): void |
| `requireSuccessfulPayment` | `?bool` | Optional | If true, the new credit block will require that the corresponding invoice is paid before it can be drawn down from.<br><br>**Default**: `false` | getRequireSuccessfulPayment(): ?bool | setRequireSuccessfulPayment(?bool requireSuccessfulPayment): void |
| `invoiceDate` | DateTime\|null | Optional | This is a container for one-of cases. | getInvoiceDate(): ?\DateTime | setInvoiceDate(?\DateTime invoiceDate): void |
| `customDueDate` | DateTime\|null | Optional | This is a container for one-of cases. | getCustomDueDate(): ?\DateTime | setCustomDueDate(?\DateTime customDueDate): void |
| `itemId` | `?string` | Optional | The ID of the Item to be used for the invoice line item. If not provided, a default 'Credits' item will be used. | getItemId(): ?string | setItemId(?string itemId): void |
| `markAsPaid` | `?bool` | Optional | If true, the new credits purchase invoice will be marked as paid.<br><br>**Default**: `false` | getMarkAsPaid(): ?bool | setMarkAsPaid(?bool markAsPaid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\IncrementCreditLedgerEntryInvoiceSettingsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$incrementCreditLedgerEntryInvoiceSettings = IncrementCreditLedgerEntryInvoiceSettingsBuilder::init(
    false
)
    ->netTerms(210)
    ->memo('memo6')
    ->requireSuccessfulPayment(false)
    ->invoiceDate(
        DateTimeHelper::fromSimpleDateRequired('2016-03-13')
    )
    ->customDueDate(
        DateTimeHelper::fromSimpleDateRequired('2016-03-13')
    )
    ->markAsPaid(false)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

