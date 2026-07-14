
# Credit Note Tiny

*This model accepts additional fields of type array.*

## Structure

`CreditNoteTiny`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | The id of the Credit note | getId(): string | setId(string id): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CreditNoteTinyBuilder;
use ApiReferenceLib\ApiHelper;

$creditNoteTiny = CreditNoteTinyBuilder::init(
    'id6'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

