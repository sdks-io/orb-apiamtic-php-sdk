
# Evaluate Price Resource

*This model accepts additional fields of type array.*

## Structure

`EvaluatePriceResource`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`EvaluatePriceGroup[]`](../../doc/models/evaluate-price-group.md) | Required | - | getData(): array | setData(array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\EvaluatePriceResourceBuilder;
use ApiReferenceLib\Models\Builders\EvaluatePriceGroupBuilder;
use ApiReferenceLib\ApiHelper;

$evaluatePriceResource = EvaluatePriceResourceBuilder::init(
    [
        EvaluatePriceGroupBuilder::init(
            [
                'String3'
            ],
            249.26,
            'amount2'
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

