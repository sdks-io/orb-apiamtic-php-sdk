
# Evaluate Multiple Price Resource

*This model accepts additional fields of type array.*

## Structure

`EvaluateMultiplePriceResource`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`EvaluatePriceResourceForMultiplePrice[]`](../../doc/models/evaluate-price-resource-for-multiple-price.md) | Required | - | getData(): array | setData(array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\EvaluateMultiplePriceResourceBuilder;
use ApiReferenceLib\Models\Builders\EvaluatePriceResourceForMultiplePriceBuilder;
use ApiReferenceLib\Models\Builders\EvaluatePriceGroupBuilder;
use ApiReferenceLib\ApiHelper;

$evaluateMultiplePriceResource = EvaluateMultiplePriceResourceBuilder::init(
    [
        EvaluatePriceResourceForMultiplePriceBuilder::init(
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
            'currency0'
        )
            ->priceId('price_id4')
            ->externalPriceId('external_price_id6')
            ->inlinePriceIndex(252)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

