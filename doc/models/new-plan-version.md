
# New Plan Version

## Structure

`NewPlanVersion`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `addPrices` | [`?(AddPlanPriceParams[])`](../../doc/models/add-plan-price-params.md) | Optional | Additional prices to be added to the plan. | getAddPrices(): ?array | setAddPrices(?array addPrices): void |
| `removePrices` | [`?(RemovePlanPriceParams[])`](../../doc/models/remove-plan-price-params.md) | Optional | Prices to be removed from the plan. | getRemovePrices(): ?array | setRemovePrices(?array removePrices): void |
| `replacePrices` | [`?(ReplacePlanPriceParams[])`](../../doc/models/replace-plan-price-params.md) | Optional | Prices to be replaced with additional prices on the plan. | getReplacePrices(): ?array | setReplacePrices(?array replacePrices): void |
| `addAdjustments` | [`?(AddPlanAdjustmentParams[])`](../../doc/models/add-plan-adjustment-params.md) | Optional | Additional adjustments to be added to the plan. | getAddAdjustments(): ?array | setAddAdjustments(?array addAdjustments): void |
| `removeAdjustments` | [`?(RemovePlanAdjustmentParams[])`](../../doc/models/remove-plan-adjustment-params.md) | Optional | Adjustments to be removed from the plan. | getRemoveAdjustments(): ?array | setRemoveAdjustments(?array removeAdjustments): void |
| `replaceAdjustments` | [`?(ReplacePlanAdjustmentParams[])`](../../doc/models/replace-plan-adjustment-params.md) | Optional | Adjustments to be replaced with additional adjustments on the plan. | getReplaceAdjustments(): ?array | setReplaceAdjustments(?array replaceAdjustments): void |
| `setAsDefault` | `?bool` | Optional | Set this new plan version as the default | getSetAsDefault(): ?bool | setSetAsDefault(?bool setAsDefault): void |
| `version` | `int` | Required | New version number. | getVersion(): int | setVersion(int version): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewPlanVersionBuilder;
use ApiReferenceLib\Models\Builders\AddPlanPriceParamsBuilder;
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
use ApiReferenceLib\Models\Builders\RemovePlanPriceParamsBuilder;
use ApiReferenceLib\Models\Builders\ReplacePlanPriceParamsBuilder;
use ApiReferenceLib\Models\Builders\AddPlanAdjustmentParamsBuilder;
use ApiReferenceLib\Models\Builders\NewPercentageDiscountBuilder;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Builders\RemovePlanAdjustmentParamsBuilder;

$newPlanVersion = NewPlanVersionBuilder::init(
    176
)
    ->addPrices(
        [
            AddPlanPriceParamsBuilder::init()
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
                ->planPhaseOrder(108)
                ->build(),
            AddPlanPriceParamsBuilder::init()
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
                ->planPhaseOrder(108)
                ->build(),
            AddPlanPriceParamsBuilder::init()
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
                ->planPhaseOrder(108)
                ->build()
        ]
    )
    ->removePrices(
        [
            RemovePlanPriceParamsBuilder::init(
                'price_id8'
            )
                ->planPhaseOrder(214)
                ->build(),
            RemovePlanPriceParamsBuilder::init(
                'price_id8'
            )
                ->planPhaseOrder(214)
                ->build()
        ]
    )
    ->replacePrices(
        [
            ReplacePlanPriceParamsBuilder::init(
                'replaces_price_id8'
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
                ->planPhaseOrder(20)
                ->build()
        ]
    )
    ->addAdjustments(
        [
            AddPlanAdjustmentParamsBuilder::init(
                NewPercentageDiscountBuilder::init(
                    176.02
                )
                    ->appliesToPriceIds(
                        [
                            'applies_to_price_ids8',
                            'applies_to_price_ids9'
                        ]
                    )
                    ->appliesToItemIds(
                        [
                            'applies_to_item_ids4',
                            'applies_to_item_ids5',
                            'applies_to_item_ids6'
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
                                ->build()
                        ]
                    )
                    ->currency('currency0')
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
                ->planPhaseOrder(4)
                ->build()
        ]
    )
    ->removeAdjustments(
        [
            RemovePlanAdjustmentParamsBuilder::init(
                'adjustment_id0'
            )
                ->planPhaseOrder(146)
                ->build()
        ]
    )
    ->build();
```

