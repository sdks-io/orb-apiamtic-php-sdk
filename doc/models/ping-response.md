
# Ping Response

*This model accepts additional fields of type array.*

## Structure

`PingResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `response` | `string` | Required | - | getResponse(): string | setResponse(string response): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PingResponseBuilder;
use ApiReferenceLib\ApiHelper;

$pingResponse = PingResponseBuilder::init(
    'response4'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

