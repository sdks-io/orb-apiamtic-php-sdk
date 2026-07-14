
# Action

*This model accepts additional fields of type array.*

## Enumeration

`Action`

## Fields

| Name |
|  --- |
| `APPLIED_TO_INVOICE` |
| `MANUAL_ADJUSTMENT` |
| `PRORATED_REFUND` |
| `REVERT_PRORATED_REFUND` |
| `RETURN_FROM_VOIDING` |
| `CREDIT_NOTE_APPLIED` |
| `CREDIT_NOTE_VOIDED` |
| `OVERPAYMENT_REFUND` |
| `EXTERNAL_PAYMENT` |
| `SMALL_INVOICE_CARRYOVER` |

## Example

```php
use ApiReferenceLib\Models\Action;

$action = Action::PRORATED_REFUND;
```

