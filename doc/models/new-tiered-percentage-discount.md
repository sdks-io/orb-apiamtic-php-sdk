
# New Tiered Percentage Discount

*This model accepts additional fields of type array.*

## Structure

`NewTieredPercentageDiscount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `appliesToPriceIds` | `?(string[])` | Optional | The set of price IDs to which this adjustment applies.<br><br>**Constraints**: *Unique Items Required* | getAppliesToPriceIds(): ?array | setAppliesToPriceIds(?array appliesToPriceIds): void |
| `appliesToItemIds` | `?(string[])` | Optional | The set of item IDs to which this adjustment applies.<br><br>**Constraints**: *Unique Items Required* | getAppliesToItemIds(): ?array | setAppliesToItemIds(?array appliesToItemIds): void |
| `appliesToAll` | `?bool` | Optional | If set, the adjustment will apply to every price on the subscription. | getAppliesToAll(): ?bool | setAppliesToAll(?bool appliesToAll): void |
| `filters` | [`?(PriceFilter[])`](../../doc/models/price-filter.md) | Optional | A list of filters that determine which prices this adjustment will apply to. | getFilters(): ?array | setFilters(?array filters): void |
| `currency` | `?string` | Optional | If set, only prices in the specified currency will have the adjustment applied. | getCurrency(): ?string | setCurrency(?string currency): void |
| `priceType` | [`?string(PriceType)`](../../doc/models/price-type.md) | Optional | If set, only prices of the specified type will have the adjustment applied. | getPriceType(): ?string | setPriceType(?string priceType): void |
| `isInvoiceLevel` | `?bool` | Optional | When false, this adjustment will be applied to a single price. Otherwise, it will be applied at the invoice level, possibly to multiple prices.<br><br>**Default**: `true` | getIsInvoiceLevel(): ?bool | setIsInvoiceLevel(?bool isInvoiceLevel): void |
| `adjustmentType` | `string` | Required, Constant | **Value**: `'tiered_percentage_discount'` | getAdjustmentType(): string | setAdjustmentType(string adjustmentType): void |
| `tiers` | [`NewTieredPercentageDiscountTier[]`](../../doc/models/new-tiered-percentage-discount-tier.md) | Required | **Constraints**: *Minimum Items*: `2` | getTiers(): array | setTiers(array tiers): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewTieredPercentageDiscountBuilder;
use ApiReferenceLib\Models\Builders\NewTieredPercentageDiscountTierBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;

$newTieredPercentageDiscount = NewTieredPercentageDiscountBuilder::init(
    [
        NewTieredPercentageDiscountTierBuilder::init(
            126.76,
            64.16
        )
            ->upperBound(84.82)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->appliesToPriceIds(
        [
            'price_1',
            'price_2'
        ]
    )
    ->appliesToItemIds(
        [
            'item_1',
            'item_2'
        ]
    )
    ->appliesToAll(false)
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
    ->currency('[
  "USD",
  "JPY",
  "credits"
]')
    ->isInvoiceLevel(true)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

