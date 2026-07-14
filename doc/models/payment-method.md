
# Payment Method

A payment method represents a customer's stored payment instrument held with an external payment
provider (such as Adyen or Stripe).

The serialization is intentionally minimal for now; provider-pulled details (e.g. card display
metadata) will be added over time.

*This model accepts additional fields of type array.*

## Structure

`PaymentMethod`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | The Orb-assigned unique identifier for the payment method. | getId(): string | setId(string id): void |
| `paymentMethodType` | [`string(PaymentMethodType)`](../../doc/models/payment-method-type.md) | Required | The type of the underlying payment instrument, e.g. `card` or `us_bank_account`. | getPaymentMethodType(): string | setPaymentMethodType(string paymentMethodType): void |
| `providerType` | `?string` | Required | The external payment provider this method belongs to, derived from the linked payment gateway connection (e.g. `adyen` or `stripe`). Null if the connection has been removed. | getProviderType(): ?string | setProviderType(?string providerType): void |
| `externalPaymentMethodId` | `string` | Required | The identifier of this payment method in the external payment provider. | getExternalPaymentMethodId(): string | setExternalPaymentMethodId(string externalPaymentMethodId): void |
| `customerId` | `string` | Required | The ID of the Orb customer this payment method is attached to. | getCustomerId(): string | setCustomerId(string customerId): void |
| `default` | `bool` | Required | Whether this is the customer's default payment method. | getDefault(): bool | setDefault(bool default): void |
| `createdAt` | `DateTime` | Required | The time at which the payment method was created. | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PaymentMethodBuilder;
use ApiReferenceLib\Models\PaymentMethodType;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$paymentMethod = PaymentMethodBuilder::init(
    'id2',
    PaymentMethodType::US_BANK_ACCOUNT,
    'external_payment_method_id2',
    'customer_id0',
    false,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->providerType('provider_type6')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

