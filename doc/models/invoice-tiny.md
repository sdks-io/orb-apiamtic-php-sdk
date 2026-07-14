
# Invoice Tiny

*This model accepts additional fields of type array.*

## Structure

`InvoiceTiny`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | The Invoice id | getId(): string | setId(string id): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\InvoiceTinyBuilder;
use ApiReferenceLib\ApiHelper;

$invoiceTiny = InvoiceTinyBuilder::init(
    'gXcsPTVyC4YZa3Sc'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

