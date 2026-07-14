
# Payment Configuration

*This model accepts additional fields of type array.*

## Structure

`PaymentConfiguration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `paymentProviders` | [`?(PaymentConfigurationItem[])`](../../doc/models/payment-configuration-item.md) | Optional | Provider-specific payment configuration. | getPaymentProviders(): ?array | setPaymentProviders(?array paymentProviders): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PaymentConfigurationBuilder;
use ApiReferenceLib\ApiHelper;

$paymentConfiguration = PaymentConfigurationBuilder::init()
    ->paymentProviders(
        [
            null
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

