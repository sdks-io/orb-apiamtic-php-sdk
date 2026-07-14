
# New Dimensional Price Configuration

*This model accepts additional fields of type array.*

## Structure

`NewDimensionalPriceConfiguration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `dimensionalPriceGroupId` | `?string` | Optional | The id of the dimensional price group to include this price in | getDimensionalPriceGroupId(): ?string | setDimensionalPriceGroupId(?string dimensionalPriceGroupId): void |
| `externalDimensionalPriceGroupId` | `?string` | Optional | The external id of the dimensional price group to include this price in | getExternalDimensionalPriceGroupId(): ?string | setExternalDimensionalPriceGroupId(?string externalDimensionalPriceGroupId): void |
| `dimensionValues` | `string[]` | Required | The list of dimension values matching (in order) the dimensions of the price group | getDimensionValues(): array | setDimensionValues(array dimensionValues): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewDimensionalPriceConfigurationBuilder;
use ApiReferenceLib\ApiHelper;

$newDimensionalPriceConfiguration = NewDimensionalPriceConfigurationBuilder::init(
    [
        'dimension_values6',
        'dimension_values7',
        'dimension_values8'
    ]
)
    ->dimensionalPriceGroupId('dimensional_price_group_id4')
    ->externalDimensionalPriceGroupId('external_dimensional_price_group_id0')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

