
# Deprecated Event Result

*This model accepts additional fields of type array.*

## Structure

`DeprecatedEventResult`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `deprecated` | `string` | Required | event_id of the deprecated event, if successfully updated | getDeprecated(): string | setDeprecated(string deprecated): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\DeprecatedEventResultBuilder;
use ApiReferenceLib\ApiHelper;

$deprecatedEventResult = DeprecatedEventResultBuilder::init(
    'deprecated2'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

