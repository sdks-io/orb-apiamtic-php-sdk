
# Billable Metric Simple

*This model accepts additional fields of type array.*

## Structure

`BillableMetricSimple`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\BillableMetricSimpleBuilder;
use ApiReferenceLib\ApiHelper;

$billableMetricSimple = BillableMetricSimpleBuilder::init(
    'id8',
    'name8'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

