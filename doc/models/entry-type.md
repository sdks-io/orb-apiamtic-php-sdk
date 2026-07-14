
# Entry Type

*This model accepts additional fields of type array.*

## Enumeration

`EntryType`

## Fields

| Name |
|  --- |
| `INCREMENT` |
| `DECREMENT` |
| `EXPIRATION_CHANGE` |
| `CREDIT_BLOCK_EXPIRY` |
| `VOID` |
| `VOID_INITIATED` |
| `AMENDMENT` |

## Example

```php
use ApiReferenceLib\Models\EntryType;

$entryType = EntryType::INCREMENT;
```

