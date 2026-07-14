
# Quantity Only Override Price

*This model accepts additional fields of type array.*

## Structure

`QuantityOnlyOverridePrice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `minimumAmount` | `?string` | Optional | The subscription's override minimum amount for the plan. | getMinimumAmount(): ?string | setMinimumAmount(?string minimumAmount): void |
| `maximumAmount` | `?string` | Optional | The subscription's override maximum amount for the plan. | getMaximumAmount(): ?string | setMaximumAmount(?string maximumAmount): void |
| `currency` | `?string` | Optional | The currency of the price. If not provided, the currency of the plan will be used. | getCurrency(): ?string | setCurrency(?string currency): void |
| `conversionRate` | `?float` | Optional | The per unit conversion rate of the price currency to the invoicing currency. | getConversionRate(): ?float | setConversionRate(?float conversionRate): void |
| `discount` | [`?DiscountOverride`](../../doc/models/discount-override.md) | Optional | The subscription's override discount for the plan. | getDiscount(): ?DiscountOverride | setDiscount(?DiscountOverride discount): void |
| `fixedPriceQuantity` | `float` | Required | The starting quantity of the price, if the price is a fixed price. | getFixedPriceQuantity(): float | setFixedPriceQuantity(float fixedPriceQuantity): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\QuantityOnlyOverridePriceBuilder;
use ApiReferenceLib\Models\Builders\DiscountOverrideBuilder;
use ApiReferenceLib\Models\DiscountType;
use ApiReferenceLib\ApiHelper;

$quantityOnlyOverridePrice = QuantityOnlyOverridePriceBuilder::init(
    'id4',
    2
)
    ->minimumAmount('1.23')
    ->maximumAmount('1.23')
    ->currency('currency4')
    ->conversionRate(70.66)
    ->discount(
        DiscountOverrideBuilder::init(
            DiscountType::AMOUNT
        )
            ->percentageDiscount(94.72)
            ->usageDiscount(64.3)
            ->amountDiscount('amount_discount4')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

