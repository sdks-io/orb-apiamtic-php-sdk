
# Percentage Discount

*This model accepts additional fields of type array.*

## Structure

`PercentageDiscount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `discountType` | `string` | Required, Constant | **Value**: `'percentage'` | getDiscountType(): string | setDiscountType(string discountType): void |
| `appliesToPriceIds` | `?(string[])` | Optional | List of price_ids that this discount applies to. For plan/plan phase discounts, this can be a subset of prices. | getAppliesToPriceIds(): ?array | setAppliesToPriceIds(?array appliesToPriceIds): void |
| `filters` | [`?(PriceFilter[])`](../../doc/models/price-filter.md) | Optional | The filters that determine which prices to apply this discount to. | getFilters(): ?array | setFilters(?array filters): void |
| `reason` | `?string` | Optional | - | getReason(): ?string | setReason(?string reason): void |
| `percentageDiscount` | `float` | Required | Only available if discount_type is `percentage`. This is a number between 0 and 1.<br><br>**Constraints**: `>= 0`, `<= 1` | getPercentageDiscount(): float | setPercentageDiscount(float percentageDiscount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PercentageDiscountBuilder;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;

$percentageDiscount = PercentageDiscountBuilder::init(
    0.15
)
    ->appliesToPriceIds(
        [
            'h74gfhdjvn7ujokd',
            '7hfgtgjnbvc3ujkl'
        ]
    )
    ->filters(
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
        ]
    )
    ->reason('reason8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

