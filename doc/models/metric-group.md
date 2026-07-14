
# Metric Group

*This model accepts additional fields of type array.*

## Structure

`MetricGroup`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `propertyKey` | `string` | Required | - | getPropertyKey(): string | setPropertyKey(string propertyKey): void |
| `propertyValue` | `string` | Required | - | getPropertyValue(): string | setPropertyValue(string propertyValue): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MetricGroupBuilder;
use ApiReferenceLib\ApiHelper;

$metricGroup = MetricGroupBuilder::init(
    'property_key2',
    'property_value6'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

