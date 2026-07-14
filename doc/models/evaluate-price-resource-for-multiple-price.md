
# Evaluate Price Resource for Multiple Price

*This model accepts additional fields of type array.*

## Structure

`EvaluatePriceResourceForMultiplePrice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `priceGroups` | [`EvaluatePriceGroup[]`](../../doc/models/evaluate-price-group.md) | Required | The computed price groups associated with input price. | getPriceGroups(): array | setPriceGroups(array priceGroups): void |
| `currency` | `string` | Required | The currency of the price | getCurrency(): string | setCurrency(string currency): void |
| `priceId` | `?string` | Optional | The ID of the price | getPriceId(): ?string | setPriceId(?string priceId): void |
| `externalPriceId` | `?string` | Optional | The external ID of the price | getExternalPriceId(): ?string | setExternalPriceId(?string externalPriceId): void |
| `inlinePriceIndex` | `?int` | Optional | The index of the inline price | getInlinePriceIndex(): ?int | setInlinePriceIndex(?int inlinePriceIndex): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\EvaluatePriceResourceForMultiplePriceBuilder;
use ApiReferenceLib\Models\Builders\EvaluatePriceGroupBuilder;
use ApiReferenceLib\ApiHelper;

$evaluatePriceResourceForMultiplePrice = EvaluatePriceResourceForMultiplePriceBuilder::init(
    [
        EvaluatePriceGroupBuilder::init(
            [
                'String1'
            ],
            43.34,
            'amount0'
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    'currency8'
)
    ->priceId('price_id8')
    ->externalPriceId('external_price_id6')
    ->inlinePriceIndex(122)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

