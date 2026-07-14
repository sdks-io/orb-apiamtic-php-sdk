
# Payment Method Type

The type of the underlying payment instrument, e.g. `card` or `us_bank_account`.

*This model accepts additional fields of type array.*

## Enumeration

`PaymentMethodType`

## Fields

| Name |
|  --- |
| `CARD` |
| `US_BANK_ACCOUNT` |
| `LINK` |
| `AMAZON_PAY` |
| `CRYPTO` |

## Example

```php
use ApiReferenceLib\Models\PaymentMethodType;

$paymentMethodType = PaymentMethodType::AMAZON_PAY;
```

