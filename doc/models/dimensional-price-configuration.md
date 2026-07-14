
# Dimensional Price Configuration

*This model accepts additional fields of type array.*

## Structure

`DimensionalPriceConfiguration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `dimensionalPriceGroupId` | `string` | Required | - | getDimensionalPriceGroupId(): string | setDimensionalPriceGroupId(string dimensionalPriceGroupId): void |
| `dimensionValues` | `string[]` | Required | - | getDimensionValues(): array | setDimensionValues(array dimensionValues): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\DimensionalPriceConfigurationBuilder;
use ApiReferenceLib\ApiHelper;

$dimensionalPriceConfiguration = DimensionalPriceConfigurationBuilder::init(
    'dimensional_price_group_id6',
    [
        'dimension_values6'
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

