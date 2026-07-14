
# Amount Discount

*This model accepts additional fields of type array.*

## Structure

`AmountDiscount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `discountType` | `string` | Required, Constant | **Value**: `'amount'` | getDiscountType(): string | setDiscountType(string discountType): void |
| `appliesToPriceIds` | `?(string[])` | Optional | List of price_ids that this discount applies to. For plan/plan phase discounts, this can be a subset of prices. | getAppliesToPriceIds(): ?array | setAppliesToPriceIds(?array appliesToPriceIds): void |
| `filters` | [`?(PriceFilter[])`](../../doc/models/price-filter.md) | Optional | The filters that determine which prices to apply this discount to. | getFilters(): ?array | setFilters(?array filters): void |
| `reason` | `?string` | Optional | - | getReason(): ?string | setReason(?string reason): void |
| `amountDiscount` | `string` | Required | Only available if discount_type is `amount`. | getAmountDiscount(): string | setAmountDiscount(string amountDiscount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AmountDiscountBuilder;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;

$amountDiscount = AmountDiscountBuilder::init(
    'amount_discount6'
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
                ->build(),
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
    ->reason('reason2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

