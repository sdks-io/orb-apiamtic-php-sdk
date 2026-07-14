
# Payment Provider 1

*This model accepts additional fields of type array.*

## Enumeration

`PaymentProvider1`

## Fields

| Name |
|  --- |
| `QUICKBOOKS` |
| `ENUM_BILLCOM` |
| `STRIPE_CHARGE` |
| `STRIPE_INVOICE` |
| `NETSUITE` |
| `ADYEN` |

## Example

```php
use ApiReferenceLib\Models\PaymentProvider1;

$paymentProvider1 = PaymentProvider1::NETSUITE;
```

