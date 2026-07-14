
# Set Default Version

## Structure

`SetDefaultVersion`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `version` | `int` | Required | Plan version to set as the default. | getVersion(): int | setVersion(int version): void |

## Example

```php
use ApiReferenceLib\Models\Builders\SetDefaultVersionBuilder;

$setDefaultVersion = SetDefaultVersionBuilder::init(
    164
)->build();
```

