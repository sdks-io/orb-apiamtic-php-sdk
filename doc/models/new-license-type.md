
# New License Type

## Structure

`NewLicenseType`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | The name of the license type.<br><br>**Constraints**: *Minimum Length*: `1` | getName(): string | setName(string name): void |
| `groupingKey` | `string` | Required | The key used for grouping licenses of this type. This is typically a user identifier field.<br><br>**Constraints**: *Minimum Length*: `1` | getGroupingKey(): string | setGroupingKey(string groupingKey): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewLicenseTypeBuilder;

$newLicenseType = NewLicenseTypeBuilder::init(
    'name8',
    'grouping_key0'
)->build();
```

