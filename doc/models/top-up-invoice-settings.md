
# Top Up Invoice Settings

*This model accepts additional fields of type array.*

## Structure

`TopUpInvoiceSettings`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `autoCollection` | `bool` | Required | Whether the credits purchase invoice should auto collect with the customer's saved payment method. | getAutoCollection(): bool | setAutoCollection(bool autoCollection): void |
| `netTerms` | `int` | Required | The net terms determines the difference between the invoice date and the issue date for the invoice. If you intend the invoice to be due on issue, set this to 0. | getNetTerms(): int | setNetTerms(int netTerms): void |
| `memo` | `?string` | Optional | An optional memo to display on the invoice. | getMemo(): ?string | setMemo(?string memo): void |
| `requireSuccessfulPayment` | `?bool` | Optional | When true, credit blocks created by this top-up will require that the corresponding invoice is paid before they are drawn down from. If any topup block is pending payment, further automatic top-ups will be paused until the invoice is paid or voided.<br><br>**Default**: `false` | getRequireSuccessfulPayment(): ?bool | setRequireSuccessfulPayment(?bool requireSuccessfulPayment): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TopUpInvoiceSettingsBuilder;
use ApiReferenceLib\ApiHelper;

$topUpInvoiceSettings = TopUpInvoiceSettingsBuilder::init(
    false,
    182
)
    ->memo('memo6')
    ->requireSuccessfulPayment(false)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

