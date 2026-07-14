
# Sub Line Item Matrix Config

*This model accepts additional fields of type array.*

## Structure

`SubLineItemMatrixConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `dimensionValues` | `string[]` | Required | The ordered dimension values for this line item. | getDimensionValues(): array | setDimensionValues(array dimensionValues): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\SubLineItemMatrixConfigBuilder;
use ApiReferenceLib\ApiHelper;

$subLineItemMatrixConfig = SubLineItemMatrixConfigBuilder::init(
    [
        'dimension_values0',
        'dimension_values1',
        'dimension_values2'
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

