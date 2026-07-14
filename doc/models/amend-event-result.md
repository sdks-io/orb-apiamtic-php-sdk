
# Amend Event Result

*This model accepts additional fields of type array.*

## Structure

`AmendEventResult`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `amended` | `string` | Required | event_id of the amended event, if successfully ingested | getAmended(): string | setAmended(string amended): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AmendEventResultBuilder;
use ApiReferenceLib\ApiHelper;

$amendEventResult = AmendEventResultBuilder::init(
    'amended8'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

