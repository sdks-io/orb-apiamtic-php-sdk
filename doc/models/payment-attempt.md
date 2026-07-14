
# Payment Attempt

*This model accepts additional fields of type array.*

## Structure

`PaymentAttempt`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | The ID of the payment attempt. | getId(): string | setId(string id): void |
| `paymentProvider` | [`?string(PaymentProvider)`](../../doc/models/payment-provider.md) | Required | The payment provider that attempted to collect the payment. | getPaymentProvider(): ?string | setPaymentProvider(?string paymentProvider): void |
| `paymentProviderId` | `?string` | Required | The ID of the payment attempt in the payment provider. | getPaymentProviderId(): ?string | setPaymentProviderId(?string paymentProviderId): void |
| `amount` | `string` | Required | The amount of the payment attempt. | getAmount(): string | setAmount(string amount): void |
| `succeeded` | `bool` | Required | Whether the payment attempt succeeded. | getSucceeded(): bool | setSucceeded(bool succeeded): void |
| `createdAt` | `DateTime` | Required | The time at which the payment attempt was created. | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `receiptPdf` | `?string` | Required | URL to the downloadable PDF version of the receipt. This field will be `null` for payment attempts that did not succeed. | getReceiptPdf(): ?string | setReceiptPdf(?string receiptPdf): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PaymentAttemptBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\PaymentProvider;
use ApiReferenceLib\ApiHelper;

$paymentAttempt = PaymentAttemptBuilder::init(
    'id6',
    'amount8',
    false,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->paymentProvider(PaymentProvider::STRIPE)
    ->paymentProviderId('payment_provider_id6')
    ->receiptPdf('https://assets.withorb.com/receipt/rUHdhmg45vY45DX/qEAeuYePaphGMdFb')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

