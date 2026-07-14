
# Minimum

*This model accepts additional fields of type array.*

## Structure

`Minimum`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `minimumAmount` | `string` | Required | Minimum amount applied | getMinimumAmount(): string | setMinimumAmount(string minimumAmount): void |
| `filters` | [`PriceFilter[]`](../../doc/models/price-filter.md) | Required | The filters that determine which prices to apply this minimum to. | getFilters(): array | setFilters(array filters): void |
| `appliesToPriceIds` | `string[]` | Required | List of price_ids that this minimum amount applies to. For plan/plan phase minimums, this can be a subset of prices. | getAppliesToPriceIds(): array | setAppliesToPriceIds(array appliesToPriceIds): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MinimumBuilder;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;

$minimum = MinimumBuilder::init(
    'minimum_amount4',
    [
        PriceFilterBuilder::init(
            Field::PRICING_UNIT_ID,
            Operator::INCLUDES,
            [
                'values0',
                'values9'
            ]
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    [
        'applies_to_price_ids4',
        'applies_to_price_ids5',
        'applies_to_price_ids6'
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

