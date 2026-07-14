
# Replace Plan Price Params

## Structure

`ReplacePlanPriceParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `price` | `?array` | Optional | The price to add to the plan | getPrice(): ?array | setPrice(?array price): void |
| `allocationPrice` | [`?NewAllocationPrice`](../../doc/models/new-allocation-price.md) | Optional | The allocation price to add to the plan. | getAllocationPrice(): ?NewAllocationPrice | setAllocationPrice(?NewAllocationPrice allocationPrice): void |
| `licenseAllocationPrice` | [`?NewLicenseAllocationUnitPrice`](../../doc/models/new-license-allocation-unit-price.md) | Optional | The license allocation price to add to the plan. | getLicenseAllocationPrice(): ?NewLicenseAllocationUnitPrice | setLicenseAllocationPrice(?NewLicenseAllocationUnitPrice licenseAllocationPrice): void |
| `replacesPriceId` | `string` | Required | The id of the price on the plan to replace in the plan. | getReplacesPriceId(): string | setReplacesPriceId(string replacesPriceId): void |
| `planPhaseOrder` | `?int` | Optional | The phase to replace this price from. | getPlanPhaseOrder(): ?int | setPlanPhaseOrder(?int planPhaseOrder): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ReplacePlanPriceParamsBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\NewAllocationPriceBuilder;
use ApiReferenceLib\Models\Cadence34;
use ApiReferenceLib\Models\Builders\CustomExpirationBuilder;
use ApiReferenceLib\Models\DurationUnit1;
use ApiReferenceLib\Models\Builders\BlockPriceFilterBuilder;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\Models\Builders\NewLicenseAllocationUnitPriceBuilder;
use ApiReferenceLib\Models\Builders\UnitConfigBuilder;
use ApiReferenceLib\Models\Cadence;
use ApiReferenceLib\Models\Builders\NewLicenseAllocationBuilder;
use ApiReferenceLib\Models\Builders\NewDimensionalPriceConfigurationBuilder;

$replacePlanPriceParams = ReplacePlanPriceParamsBuilder::init(
    'replaces_price_id2'
)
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
    ->licenseAllocationPrice(
        NewLicenseAllocationUnitPriceBuilder::init(
            UnitConfigBuilder::init(
                'unit_amount6'
            )
                ->prorated(false)
                ->build(),
            'name0',
            'item_id0',
            Cadence::ONE_TIME,
            [
                NewLicenseAllocationBuilder::init(
                    'currency4',
                    'amount6'
                )
                    ->writeOffOverage(false)
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build(),
                NewLicenseAllocationBuilder::init(
                    'currency4',
                    'amount6'
                )
                    ->writeOffOverage(false)
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build(),
                NewLicenseAllocationBuilder::init(
                    'currency4',
                    'amount6'
                )
                    ->writeOffOverage(false)
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            ]
        )
            ->metadata(
                [
                    'key0' => 'metadata7',
                    'key1' => 'metadata6'
                ]
            )
            ->externalPriceId('external_price_id4')
            ->dimensionalPriceConfiguration(
                NewDimensionalPriceConfigurationBuilder::init(
                    [
                        'dimension_values0',
                        'dimension_values1',
                        'dimension_values2'
                    ]
                )
                    ->dimensionalPriceGroupId('dimensional_price_group_id2')
                    ->externalDimensionalPriceGroupId('external_dimensional_price_group_id6')
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->licenseTypeId('license_type_id4')
            ->billableMetricId('billable_metric_id0')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->planPhaseOrder(52)
    ->build();
```

