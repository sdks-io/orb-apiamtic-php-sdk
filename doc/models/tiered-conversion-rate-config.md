
# Tiered Conversion Rate Config

*This model accepts additional fields of type array.*

## Structure

`TieredConversionRateConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `conversionRateType` | `string` | Required, Constant | **Value**: `'tiered'` | getConversionRateType(): string | setConversionRateType(string conversionRateType): void |
| `tieredConfig` | [`ConversionRateTieredConfig`](../../doc/models/conversion-rate-tiered-config.md) | Required | - | getTieredConfig(): ConversionRateTieredConfig | setTieredConfig(ConversionRateTieredConfig tieredConfig): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\TieredConversionRateConfigBuilder;
use ApiReferenceLib\Models\Builders\ConversionRateTieredConfigBuilder;
use ApiReferenceLib\Models\Builders\ConversionRateTierBuilder;
use ApiReferenceLib\ApiHelper;

$tieredConversionRateConfig = TieredConversionRateConfigBuilder::init(
    ConversionRateTieredConfigBuilder::init(
        [
            ConversionRateTierBuilder::init(
                183.82,
                'unit_amount4'
            )
                ->lastUnit(4.86)
                ->build()
        ]
    )->build()
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

