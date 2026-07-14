
# Subscription Change Minified

*This model accepts additional fields of type array.*

## Structure

`SubscriptionChangeMinified`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\SubscriptionChangeMinifiedBuilder;
use ApiReferenceLib\ApiHelper;

$subscriptionChangeMinified = SubscriptionChangeMinifiedBuilder::init(
    'id2'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

