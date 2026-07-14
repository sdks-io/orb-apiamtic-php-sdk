
# Change Option

Determines when the change takes effect. Note that if `effective_date` is specified, this defaults to `effective_date`. Otherwise, this defaults to `immediate` unless it's explicitly set to `upcoming_invoice`.

*This model accepts additional fields of type array.*

## Enumeration

`ChangeOption`

## Fields

| Name |
|  --- |
| `IMMEDIATE` |
| `UPCOMING_INVOICE` |
| `EFFECTIVE_DATE` |

## Example

```php
use ApiReferenceLib\Models\ChangeOption;

$changeOption = ChangeOption::EFFECTIVE_DATE;
```

