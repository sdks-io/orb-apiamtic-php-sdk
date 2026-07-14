
# Conversion Rate Tiered Config

## Structure

`ConversionRateTieredConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tiers` | [`ConversionRateTier[]`](../../doc/models/conversion-rate-tier.md) | Required | Tiers for rating based on total usage quantities into the specified tier | getTiers(): array | setTiers(array tiers): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ConversionRateTieredConfigBuilder;
use ApiReferenceLib\Models\Builders\ConversionRateTierBuilder;

$conversionRateTieredConfig = ConversionRateTieredConfigBuilder::init(
    [
        ConversionRateTierBuilder::init(
            183.82,
            'unit_amount4'
        )
            ->lastUnit(4.86)
            ->build()
    ]
)->build();
```

