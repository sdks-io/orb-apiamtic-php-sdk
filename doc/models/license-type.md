
# License Type

The LicenseType resource represents a type of license that can be assigned to users.
License types are used during billing by grouping metrics on the configured grouping key.

*This model accepts additional fields of type array.*

## Structure

`LicenseType`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | The Orb-assigned unique identifier for the license type. | getId(): string | setId(string id): void |
| `name` | `string` | Required | The name of the license type. | getName(): string | setName(string name): void |
| `groupingKey` | `string` | Required | The key used for grouping licenses of this type. This is typically a user identifier field. | getGroupingKey(): string | setGroupingKey(string groupingKey): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\LicenseTypeBuilder;
use ApiReferenceLib\ApiHelper;

$licenseType = LicenseTypeBuilder::init(
    'id0',
    'name0',
    'grouping_key2'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

