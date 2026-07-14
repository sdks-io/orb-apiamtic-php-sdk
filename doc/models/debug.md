
# Debug

*This model accepts additional fields of type array.*

## Structure

`Debug`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `duplicate` | `string[]` | Required | - | getDuplicate(): array | setDuplicate(array duplicate): void |
| `ingested` | `string[]` | Required | - | getIngested(): array | setIngested(array ingested): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\DebugBuilder;
use ApiReferenceLib\ApiHelper;

$debug = DebugBuilder::init(
    [
        'duplicate6',
        'duplicate7'
    ],
    [
        'ingested3',
        'ingested4',
        'ingested5'
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

