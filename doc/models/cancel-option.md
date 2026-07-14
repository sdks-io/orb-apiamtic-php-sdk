
# Cancel Option

Determines the timing of subscription cancellation

*This model accepts additional fields of type array.*

## Enumeration

`CancelOption`

## Fields

| Name |
|  --- |
| `END_OF_SUBSCRIPTION_TERM` |
| `IMMEDIATE` |
| `REQUESTED_DATE` |

## Example

```php
use ApiReferenceLib\Models\CancelOption;

$cancelOption = CancelOption::IMMEDIATE;
```

