
# Backfill Status

The status of the backfill.

*This model accepts additional fields of type array.*

## Enumeration

`BackfillStatus`

## Fields

| Name |
|  --- |
| `PENDING` |
| `REFLECTED` |
| `PENDING_REVERT` |
| `REVERTED` |

## Example

```php
use ApiReferenceLib\Models\BackfillStatus;

$backfillStatus = BackfillStatus::PENDING_REVERT;
```

