
# Payment Configuration Item

*This model accepts additional fields of type array.*

## Structure

`PaymentConfigurationItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `providerType` | `string` | Required, Constant | The payment provider to configure.<br><br>**Value**: `'stripe'` | getProviderType(): string | setProviderType(string providerType): void |
| `excludedPaymentMethodTypes` | `?(string[])` | Optional | List of Stripe payment method types to exclude for this customer. Excluded payment methods will not be available for the customer to select during payment, and will not be used for auto-collection. If a customer's default payment method becomes excluded, Orb will attempt to use the next available compatible payment method for auto-collection. | getExcludedPaymentMethodTypes(): ?array | setExcludedPaymentMethodTypes(?array excludedPaymentMethodTypes): void |
| `defaultSharedPaymentToken` | `?string` | Optional | The ID of a shared payment token granted by an agent to use as the default payment instrument for this customer. When set, auto-collection will use this token instead of the customer's default payment method. | getDefaultSharedPaymentToken(): ?string | setDefaultSharedPaymentToken(?string defaultSharedPaymentToken): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PaymentConfigurationItemBuilder;
use ApiReferenceLib\ApiHelper;

$paymentConfigurationItem = PaymentConfigurationItemBuilder::init()
    ->excludedPaymentMethodTypes(
        []
    )
    ->defaultSharedPaymentToken('default_shared_payment_token2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

