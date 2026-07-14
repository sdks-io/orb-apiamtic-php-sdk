
# Plan Version

The PlanVersion resource represents the prices and adjustments present on a specific version of a plan.

*This model accepts additional fields of type array.*

## Structure

`PlanVersion`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `createdAt` | `DateTime` | Required | - | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `version` | `int` | Required | - | getVersion(): int | setVersion(int version): void |
| `planPhases` | [`?(PlanVersionPhase[])`](../../doc/models/plan-version-phase.md) | Required | - | getPlanPhases(): ?array | setPlanPhases(?array planPhases): void |
| `prices` | array<[UnitPrice](../../doc/models/unit-price.md)\|[TieredPrice](../../doc/models/tiered-price.md)\|[BulkPrice](../../doc/models/bulk-price.md)\|[BulkWithFiltersPrice](../../doc/models/bulk-with-filters-price.md)\|[PackagePrice](../../doc/models/package-price.md)\|[MatrixPrice](../../doc/models/matrix-price.md)\|[ThresholdTotalAmountPrice](../../doc/models/threshold-total-amount-price.md)\|Tiered[PackagePrice](../../doc/models/package-price.md)\|[TieredWithMinimumPrice](../../doc/models/tiered-with-minimum-price.md)\|Grouped[TieredPrice](../../doc/models/tiered-price.md)\|[TieredPackageWithMinimumPrice](../../doc/models/tiered-package-with-minimum-price.md)\|[PackageWithAllocationPrice](../../doc/models/package-with-allocation-price.md)\|[UnitWithPercentPrice](../../doc/models/unit-with-percent-price.md)\|[MatrixWithAllocationPrice](../../doc/models/matrix-with-allocation-price.md)\|[MatrixWithThresholdDiscountsPrice](../../doc/models/matrix-with-threshold-discounts-price.md)\|[TieredWithProrationPrice](../../doc/models/tiered-with-proration-price.md)\|[UnitWithProrationPrice](../../doc/models/unit-with-proration-price.md)\|[GroupedAllocationPrice](../../doc/models/grouped-allocation-price.md)\|[BulkWithProrationPrice](../../doc/models/bulk-with-proration-price.md)\|[GroupedWithProratedMinimumPrice](../../doc/models/grouped-with-prorated-minimum-price.md)\|[GroupedWithMeteredMinimumPrice](../../doc/models/grouped-with-metered-minimum-price.md)\|[GroupedWithMinMaxThresholdsPrice](../../doc/models/grouped-with-min-max-thresholds-price.md)\|[MatrixWithDisplayNamePrice](../../doc/models/matrix-with-display-name-price.md)\|GroupedTiered[PackagePrice](../../doc/models/package-price.md)\|MaxGroupTiered[PackagePrice](../../doc/models/package-price.md)\|[ScalableMatrixWithUnitPricingPrice](../../doc/models/scalable-matrix-with-unit-pricing-price.md)\|[ScalableMatrixWithTieredPricingPrice](../../doc/models/scalable-matrix-with-tiered-pricing-price.md)\|CumulativeGrouped[BulkPrice](../../doc/models/bulk-price.md)\|Cumulative[GroupedAllocationPrice](../../doc/models/grouped-allocation-price.md)\|[DailyCreditAllowancePrice](../../doc/models/daily-credit-allowance-price.md)\|[MeteredAllowancePrice](../../doc/models/metered-allowance-price.md)\|[MinimumCompositePrice](../../doc/models/minimum-composite-price.md)\|[PercentCompositePrice](../../doc/models/percent-composite-price.md)\|[EventOutputPrice](../../doc/models/event-output-price.md)> | Required | The Price resource represents a price that can be billed on a subscription, resulting in a charge on an invoice in<br>the form of an invoice line item. Prices take a quantity and determine an amount to bill.<br><br>Orb supports a few different pricing models out of the box. Each of these models is serialized differently in a<br>given Price object. The model_type field determines the key for the configuration object that is present.<br><br>For more on the types of prices, see [the core concepts documentation](/core-concepts#plan-and-price)<br><br>**Constraints**: *Unique Items Required* | getPrices(): array | setPrices(array prices): void |
| `adjustments` | array<[PlanPhaseUsageDiscountAdjustment](../../doc/models/plan-phase-usage-discount-adjustment.md)\|[PlanPhase[AmountDiscount](../../doc/models/amount-discount.md)Adjustment]($m/PlanPhase[AmountDiscount](../../doc/models/amount-discount.md)Adjustment)\|[PlanPhase[PercentageDiscount](../../doc/models/percentage-discount.md)Adjustment]($m/PlanPhase[PercentageDiscount](../../doc/models/percentage-discount.md)Adjustment)\|[PlanPhaseTiered[PercentageDiscount](../../doc/models/percentage-discount.md)Adjustment]($m/PlanPhaseTiered[PercentageDiscount](../../doc/models/percentage-discount.md)Adjustment)\|[PlanPhaseMinimumAdjustment](../../doc/models/plan-phase-minimum-adjustment.md)\|[PlanPhaseMaximumAdjustment](../../doc/models/plan-phase-maximum-adjustment.md)> | Required | Adjustments for this plan. If the plan has phases, this includes adjustments across all phases of the plan.<br><br>**Constraints**: *Unique Items Required* | getAdjustments(): array | setAdjustments(array adjustments): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PlanVersionBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\UnitPriceBuilder;
use ApiReferenceLib\Models\Builders\UnitConfigBuilder;
use ApiReferenceLib\Models\PriceType6;
use ApiReferenceLib\Models\Cadence104;
use ApiReferenceLib\Models\BillingMode;
use ApiReferenceLib\Models\Builders\BillingCycleConfigurationBuilder;
use ApiReferenceLib\Models\DurationUnit1;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\ItemSlimBuilder;
use ApiReferenceLib\Models\Builders\BillableMetricTinyBuilder;
use ApiReferenceLib\Models\Builders\DimensionalPriceConfigurationBuilder;
use ApiReferenceLib\Models\Builders\AllocationBuilder;
use ApiReferenceLib\Models\Builders\CustomExpirationBuilder;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\Models\Builders\LicenseTypeBuilder;
use ApiReferenceLib\Models\Builders\MinimumBuilder;
use ApiReferenceLib\Models\Builders\MaximumBuilder;
use ApiReferenceLib\Models\Builders\PlanPhaseUsageDiscountAdjustmentBuilder;
use ApiReferenceLib\Models\Builders\PlanVersionPhaseBuilder;
use ApiReferenceLib\Models\DurationUnit3;

$planVersion = PlanVersionBuilder::init(
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    76,
    [
        UnitPriceBuilder::init(
            UnitConfigBuilder::init(
                'unit_amount6'
            )
                ->prorated(false)
                ->build(),
            [
                'key0' => 'metadata7',
                'key1' => 'metadata8'
            ],
            'id6',
            'name6',
            PriceType6::USAGE_PRICE,
            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
            Cadence104::QUARTERLY,
            BillingMode::IN_ADVANCE,
            BillingCycleConfigurationBuilder::init(
                52,
                DurationUnit1::DAY
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            'currency6',
            ItemSlimBuilder::init(
                'id2',
                'name2'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        )
            ->externalPriceId('external_price_id8')
            ->replacesPriceId('replaces_price_id0')
            ->invoicingCycleConfiguration(
                BillingCycleConfigurationBuilder::init(
                    6,
                    DurationUnit1::DAY
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->billableMetric(
                BillableMetricTinyBuilder::init(
                    'id8'
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->dimensionalPriceConfiguration(
                DimensionalPriceConfigurationBuilder::init(
                    'dimensional_price_group_id2',
                    [
                        'dimension_values0',
                        'dimension_values1',
                        'dimension_values2'
                    ]
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->fixedPriceQuantity(54.44)
            ->planPhaseOrder(222)
            ->conversionRate(48.48)
            ->conversionRateConfig(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->creditAllocation(
                AllocationBuilder::init(
                    'currency4',
                    false
                )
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
                    ->licenseTypeId('license_type_id8')
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->compositePriceFilters(
                [
                    PriceFilterBuilder::init(
                        Field::PRICE_TYPE,
                        Operator::INCLUDES,
                        [
                            'values8',
                            'values7'
                        ]
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build(),
                    PriceFilterBuilder::init(
                        Field::PRICE_TYPE,
                        Operator::INCLUDES,
                        [
                            'values8',
                            'values7'
                        ]
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build(),
                    PriceFilterBuilder::init(
                        Field::PRICE_TYPE,
                        Operator::INCLUDES,
                        [
                            'values8',
                            'values7'
                        ]
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
            ->invoiceGroupingKey('invoice_grouping_key6')
            ->licenseType(
                LicenseTypeBuilder::init(
                    'id0',
                    'name0',
                    'grouping_key2'
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->discount(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->minimum(
                MinimumBuilder::init(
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
                    ->build()
            )
            ->minimumAmount('minimum_amount6')
            ->maximum(
                MaximumBuilder::init(
                    'maximum_amount4',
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
                        'applies_to_price_ids6',
                        'applies_to_price_ids7',
                        'applies_to_price_ids8'
                    ]
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->maximumAmount('maximum_amount8')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build(),
        UnitPriceBuilder::init(
            UnitConfigBuilder::init(
                'unit_amount6'
            )
                ->prorated(false)
                ->build(),
            [
                'key0' => 'metadata7',
                'key1' => 'metadata8'
            ],
            'id6',
            'name6',
            PriceType6::USAGE_PRICE,
            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
            Cadence104::QUARTERLY,
            BillingMode::IN_ADVANCE,
            BillingCycleConfigurationBuilder::init(
                52,
                DurationUnit1::DAY
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            'currency6',
            ItemSlimBuilder::init(
                'id2',
                'name2'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        )
            ->externalPriceId('external_price_id8')
            ->replacesPriceId('replaces_price_id0')
            ->invoicingCycleConfiguration(
                BillingCycleConfigurationBuilder::init(
                    6,
                    DurationUnit1::DAY
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->billableMetric(
                BillableMetricTinyBuilder::init(
                    'id8'
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->dimensionalPriceConfiguration(
                DimensionalPriceConfigurationBuilder::init(
                    'dimensional_price_group_id2',
                    [
                        'dimension_values0',
                        'dimension_values1',
                        'dimension_values2'
                    ]
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->fixedPriceQuantity(54.44)
            ->planPhaseOrder(222)
            ->conversionRate(48.48)
            ->conversionRateConfig(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->creditAllocation(
                AllocationBuilder::init(
                    'currency4',
                    false
                )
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
                    ->licenseTypeId('license_type_id8')
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->compositePriceFilters(
                [
                    PriceFilterBuilder::init(
                        Field::PRICE_TYPE,
                        Operator::INCLUDES,
                        [
                            'values8',
                            'values7'
                        ]
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build(),
                    PriceFilterBuilder::init(
                        Field::PRICE_TYPE,
                        Operator::INCLUDES,
                        [
                            'values8',
                            'values7'
                        ]
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build(),
                    PriceFilterBuilder::init(
                        Field::PRICE_TYPE,
                        Operator::INCLUDES,
                        [
                            'values8',
                            'values7'
                        ]
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
            ->invoiceGroupingKey('invoice_grouping_key6')
            ->licenseType(
                LicenseTypeBuilder::init(
                    'id0',
                    'name0',
                    'grouping_key2'
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->discount(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->minimum(
                MinimumBuilder::init(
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
                    ->build()
            )
            ->minimumAmount('minimum_amount6')
            ->maximum(
                MaximumBuilder::init(
                    'maximum_amount4',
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
                        'applies_to_price_ids6',
                        'applies_to_price_ids7',
                        'applies_to_price_ids8'
                    ]
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->maximumAmount('maximum_amount8')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build(),
        UnitPriceBuilder::init(
            UnitConfigBuilder::init(
                'unit_amount6'
            )
                ->prorated(false)
                ->build(),
            [
                'key0' => 'metadata7',
                'key1' => 'metadata8'
            ],
            'id6',
            'name6',
            PriceType6::USAGE_PRICE,
            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
            Cadence104::QUARTERLY,
            BillingMode::IN_ADVANCE,
            BillingCycleConfigurationBuilder::init(
                52,
                DurationUnit1::DAY
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            'currency6',
            ItemSlimBuilder::init(
                'id2',
                'name2'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        )
            ->externalPriceId('external_price_id8')
            ->replacesPriceId('replaces_price_id0')
            ->invoicingCycleConfiguration(
                BillingCycleConfigurationBuilder::init(
                    6,
                    DurationUnit1::DAY
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->billableMetric(
                BillableMetricTinyBuilder::init(
                    'id8'
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->dimensionalPriceConfiguration(
                DimensionalPriceConfigurationBuilder::init(
                    'dimensional_price_group_id2',
                    [
                        'dimension_values0',
                        'dimension_values1',
                        'dimension_values2'
                    ]
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->fixedPriceQuantity(54.44)
            ->planPhaseOrder(222)
            ->conversionRate(48.48)
            ->conversionRateConfig(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->creditAllocation(
                AllocationBuilder::init(
                    'currency4',
                    false
                )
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
                    ->licenseTypeId('license_type_id8')
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->compositePriceFilters(
                [
                    PriceFilterBuilder::init(
                        Field::PRICE_TYPE,
                        Operator::INCLUDES,
                        [
                            'values8',
                            'values7'
                        ]
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build(),
                    PriceFilterBuilder::init(
                        Field::PRICE_TYPE,
                        Operator::INCLUDES,
                        [
                            'values8',
                            'values7'
                        ]
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build(),
                    PriceFilterBuilder::init(
                        Field::PRICE_TYPE,
                        Operator::INCLUDES,
                        [
                            'values8',
                            'values7'
                        ]
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
            ->invoiceGroupingKey('invoice_grouping_key6')
            ->licenseType(
                LicenseTypeBuilder::init(
                    'id0',
                    'name0',
                    'grouping_key2'
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->discount(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->minimum(
                MinimumBuilder::init(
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
                    ->build()
            )
            ->minimumAmount('minimum_amount6')
            ->maximum(
                MaximumBuilder::init(
                    'maximum_amount4',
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
                        'applies_to_price_ids6',
                        'applies_to_price_ids7',
                        'applies_to_price_ids8'
                    ]
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->maximumAmount('maximum_amount8')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    [
        PlanPhaseUsageDiscountAdjustmentBuilder::init(
            'id2',
            false,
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
                'applies_to_price_ids0',
                'applies_to_price_ids1',
                'applies_to_price_ids2'
            ],
            88.68
        )
            ->reason('reason2')
            ->replacesAdjustmentId('replaces_adjustment_id2')
            ->planPhaseOrder(218)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build(),
        PlanPhaseUsageDiscountAdjustmentBuilder::init(
            'id2',
            false,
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
                'applies_to_price_ids0',
                'applies_to_price_ids1',
                'applies_to_price_ids2'
            ],
            88.68
        )
            ->reason('reason2')
            ->replacesAdjustmentId('replaces_adjustment_id2')
            ->planPhaseOrder(218)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->planPhases(
        [
            PlanVersionPhaseBuilder::init(
                'id4',
                'name4',
                4
            )
                ->description('description6')
                ->duration(140)
                ->durationUnit(DurationUnit3::SEMI_ANNUAL)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

