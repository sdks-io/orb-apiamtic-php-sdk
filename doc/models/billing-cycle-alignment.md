
# Billing Cycle Alignment

*This model accepts additional fields of type array.*

## Enumeration

`BillingCycleAlignment`

## Fields

| Name |
|  --- |
| `UNCHANGED` |
| `PLAN_CHANGE_DATE` |
| `START_OF_MONTH` |

## Example

```php
use ApiReferenceLib\Models\BillingCycleAlignment;

$billingCycleAlignment = BillingCycleAlignment::START_OF_MONTH;
```

