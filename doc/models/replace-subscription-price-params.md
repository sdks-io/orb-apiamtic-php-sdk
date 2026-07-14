
# Replace Subscription Price Params

*This model accepts additional fields of type array.*

## Structure

`ReplaceSubscriptionPriceParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `priceId` | `?string` | Optional | The id of the price to add to the subscription. | getPriceId(): ?string | setPriceId(?string priceId): void |
| `externalPriceId` | `?string` | Optional | The external price id of the price to add to the subscription. | getExternalPriceId(): ?string | setExternalPriceId(?string externalPriceId): void |
| `price` | `?array` | Optional | The definition of a new price to create and add to the subscription. | getPrice(): ?array | setPrice(?array price): void |
| `allocationPrice` | [`?NewAllocationPrice`](../../doc/models/new-allocation-price.md) | Optional | The definition of a new allocation price to create and add to the subscription. | getAllocationPrice(): ?NewAllocationPrice | setAllocationPrice(?NewAllocationPrice allocationPrice): void |
| `fixedPriceQuantity` | `?float` | Optional | The new quantity of the price, if the price is a fixed price. | getFixedPriceQuantity(): ?float | setFixedPriceQuantity(?float fixedPriceQuantity): void |
| `replacesPriceId` | `string` | Required | The id of the price on the plan to replace in the subscription. | getReplacesPriceId(): string | setReplacesPriceId(string replacesPriceId): void |
| `minimumAmount` | `?string` | Optional | [DEPRECATED] Use add_adjustments instead. The subscription's minimum amount for the replacement price. | getMinimumAmount(): ?string | setMinimumAmount(?string minimumAmount): void |
| `maximumAmount` | `?string` | Optional | [DEPRECATED] Use add_adjustments instead. The subscription's maximum amount for the replacement price. | getMaximumAmount(): ?string | setMaximumAmount(?string maximumAmount): void |
| `discounts` | [`?(DiscountOverride[])`](../../doc/models/discount-override.md) | Optional | [DEPRECATED] Use add_adjustments instead. The subscription's discounts for the replacement price. | getDiscounts(): ?array | setDiscounts(?array discounts): void |
| `metricParameterOverrides` | `?array` | Optional | Override values for parameterized billable metric variables. Keys are parameter names, values are the override values. | getMetricParameterOverrides(): ?array | setMetricParameterOverrides(?array metricParameterOverrides): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ReplaceSubscriptionPriceParamsBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\NewAllocationPriceBuilder;
use ApiReferenceLib\Models\Cadence34;
use ApiReferenceLib\Models\Builders\CustomExpirationBuilder;
use ApiReferenceLib\Models\DurationUnit1;
use ApiReferenceLib\Models\Builders\BlockPriceFilterBuilder;
use ApiReferenceLib\Models\Operator;

$replaceSubscriptionPriceParams = ReplaceSubscriptionPriceParamsBuilder::init(
    'replaces_price_id8'
)
    ->priceId('h74gfhdjvn7ujokd')
    ->externalPriceId('external_price_id')
    ->price(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->allocationPrice(
        NewAllocationPriceBuilder::init(
            'currency6',
            'amount8',
            Cadence34::QUARTERLY
        )
            ->metadata(
                [
                    'key0' => 'metadata7'
                ]
            )
            ->expiresAtEndOfCadence(false)
            ->customExpiration(
                CustomExpirationBuilder::init(
                    26,
                    DurationUnit1::DAY
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->filters(
                [
                    BlockPriceFilterBuilder::init(
                        Operator::INCLUDES,
                        [
                            'values0',
                            'values9'
                        ]
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build(),
                    BlockPriceFilterBuilder::init(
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
            ->perUnitCostBasis('per_unit_cost_basis4')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->fixedPriceQuantity(2)
    ->minimumAmount('1.23')
    ->maximumAmount('1.23')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

