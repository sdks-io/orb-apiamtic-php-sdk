
# Add Subscription Price Params

*This model accepts additional fields of type array.*

## Structure

`AddSubscriptionPriceParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `priceId` | `?string` | Optional | The id of the price to add to the subscription. | getPriceId(): ?string | setPriceId(?string priceId): void |
| `externalPriceId` | `?string` | Optional | The external price id of the price to add to the subscription. | getExternalPriceId(): ?string | setExternalPriceId(?string externalPriceId): void |
| `price` | `?array` | Optional | The definition of a new price to create and add to the subscription. | getPrice(): ?array | setPrice(?array price): void |
| `allocationPrice` | [`?NewAllocationPrice`](../../doc/models/new-allocation-price.md) | Optional | The definition of a new allocation price to create and add to the subscription. | getAllocationPrice(): ?NewAllocationPrice | setAllocationPrice(?NewAllocationPrice allocationPrice): void |
| `startDate` | `?DateTime` | Optional | The start date of the price interval. This is the date that the price will start billing on the subscription. If null, billing will start when the phase or subscription starts. | getStartDate(): ?\DateTime | setStartDate(?\DateTime startDate): void |
| `endDate` | `?DateTime` | Optional | The end date of the price interval. This is the date that the price will stop billing on the subscription. If null, billing will end when the phase or subscription ends. | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `planPhaseOrder` | `?int` | Optional | The phase to add this price to. | getPlanPhaseOrder(): ?int | setPlanPhaseOrder(?int planPhaseOrder): void |
| `minimumAmount` | `?string` | Optional | [DEPRECATED] Use add_adjustments instead. The subscription's minimum amount for this price. | getMinimumAmount(): ?string | setMinimumAmount(?string minimumAmount): void |
| `maximumAmount` | `?string` | Optional | [DEPRECATED] Use add_adjustments instead. The subscription's maximum amount for this price. | getMaximumAmount(): ?string | setMaximumAmount(?string maximumAmount): void |
| `discounts` | [`?(DiscountOverride[])`](../../doc/models/discount-override.md) | Optional | [DEPRECATED] Use add_adjustments instead. The subscription's discounts for this price. | getDiscounts(): ?array | setDiscounts(?array discounts): void |
| `metricParameterOverrides` | `?array` | Optional | Override values for parameterized billable metric variables. Keys are parameter names, values are the override values. | getMetricParameterOverrides(): ?array | setMetricParameterOverrides(?array metricParameterOverrides): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AddSubscriptionPriceParamsBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\NewAllocationPriceBuilder;
use ApiReferenceLib\Models\Cadence34;
use ApiReferenceLib\Models\Builders\CustomExpirationBuilder;
use ApiReferenceLib\Models\DurationUnit1;
use ApiReferenceLib\Models\Builders\BlockPriceFilterBuilder;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\Utils\DateTimeHelper;

$addSubscriptionPriceParams = AddSubscriptionPriceParamsBuilder::init()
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
    ->startDate(DateTimeHelper::fromRfc3339DateTime('2023-05-01T00:00:00Z'))
    ->endDate(DateTimeHelper::fromRfc3339DateTime('2023-07-10T00:00:00Z'))
    ->minimumAmount('1.23')
    ->maximumAmount('1.23')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

