
# Customer Minified

*This model accepts additional fields of type array.*

## Structure

`CustomerMinified`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `externalCustomerId` | `?string` | Required | - | getExternalCustomerId(): ?string | setExternalCustomerId(?string externalCustomerId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CustomerMinifiedBuilder;
use ApiReferenceLib\ApiHelper;

$customerMinified = CustomerMinifiedBuilder::init(
    'id0'
)
    ->externalCustomerId('external_customer_id6')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

