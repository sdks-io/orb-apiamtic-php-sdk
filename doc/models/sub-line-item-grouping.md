
# Sub Line Item Grouping

*This model accepts additional fields of type array.*

## Structure

`SubLineItemGrouping`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `key` | `string` | Required | - | getKey(): string | setKey(string key): void |
| `value` | `?string` | Required | No value indicates the default group | getValue(): ?string | setValue(?string value): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\SubLineItemGroupingBuilder;
use ApiReferenceLib\ApiHelper;

$subLineItemGrouping = SubLineItemGroupingBuilder::init(
    'region'
)
    ->value('west')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

