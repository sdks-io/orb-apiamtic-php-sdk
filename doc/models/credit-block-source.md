
# Credit Block Source

How this credit block was created: `allocation` (a subscription's recurring credit allocation), `top_up` (an automatic balance-threshold top-up), or `manual` (a manual credit ledger increment, including credits voided or expired off another block).

*This model accepts additional fields of type array.*

## Enumeration

`CreditBlockSource`

## Fields

| Name |
|  --- |
| `ALLOCATION` |
| `TOP_UP` |
| `MANUAL` |

## Example

```php
use ApiReferenceLib\Models\CreditBlockSource;

$creditBlockSource = CreditBlockSource::ALLOCATION;
```

