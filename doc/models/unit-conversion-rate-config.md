
# Unit Conversion Rate Config

*This model accepts additional fields of type array.*

## Structure

`UnitConversionRateConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `conversionRateType` | `string` | Required, Constant | **Value**: `'unit'` | getConversionRateType(): string | setConversionRateType(string conversionRateType): void |
| `unitConfig` | [`ConversionRateUnitConfig`](../../doc/models/conversion-rate-unit-config.md) | Required | - | getUnitConfig(): ConversionRateUnitConfig | setUnitConfig(ConversionRateUnitConfig unitConfig): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\UnitConversionRateConfigBuilder;
use ApiReferenceLib\Models\Builders\ConversionRateUnitConfigBuilder;
use ApiReferenceLib\ApiHelper;

$unitConversionRateConfig = UnitConversionRateConfigBuilder::init(
    ConversionRateUnitConfigBuilder::init(
        'unit_amount6'
    )->build()
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

