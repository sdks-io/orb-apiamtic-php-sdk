
# Plans

*This model accepts additional fields of type array.*

## Structure

`Plans`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`Plan[]`](../../doc/models/plan.md) | Required | - | getData(): array | setData(array data): void |
| `paginationMetadata` | [`PaginationMetadata`](../../doc/models/pagination-metadata.md) | Required | - | getPaginationMetadata(): PaginationMetadata | setPaginationMetadata(PaginationMetadata paginationMetadata): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PlansBuilder;
use ApiReferenceLib\Models\Builders\PlanBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Status;
use ApiReferenceLib\Models\Builders\ProductBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\TrialConfigBuilder;
use ApiReferenceLib\Models\Builders\UnitPriceBuilder;
use ApiReferenceLib\Models\Builders\UnitConfigBuilder;
use ApiReferenceLib\Models\PriceType6;
use ApiReferenceLib\Models\Cadence104;
use ApiReferenceLib\Models\BillingMode;
use ApiReferenceLib\Models\Builders\BillingCycleConfigurationBuilder;
use ApiReferenceLib\Models\DurationUnit1;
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
use ApiReferenceLib\Models\Builders\PlanPhaseBuilder;
use ApiReferenceLib\Models\DurationUnit3;
use ApiReferenceLib\Models\Builders\PlanMinifiedBuilder;
use ApiReferenceLib\Models\Builders\PaginationMetadataBuilder;

$plans = PlansBuilder::init(
    [
        PlanBuilder::init(
            [
                'key0' => 'metadata7',
                'key1' => 'metadata6'
            ],
            'id0',
            'name0',
            'description0',
            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
            Status::ARCHIVED,
            ProductBuilder::init(
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                'id0',
                'name0'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            110,
            TrialConfigBuilder::init()
                ->trialPeriod(252)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            'currency0',
            'invoicing_currency8',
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
            ->maximumAmount('maximum_amount6')
            ->minimumAmount('minimum_amount8')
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
            ->discount(ApiHelper::deserialize('{"discount_type":"percentage","applies_to_price_ids":["h74gfhdjvn7ujokd","7hfgtgjnbvc3ujkl"],"percentage_discount":0.15}'))
            ->planPhases(
                [
                    PlanPhaseBuilder::init(
                        'id4',
                        'name4',
                        4
                    )
                        ->description('description6')
                        ->duration(140)
                        ->durationUnit(DurationUnit3::SEMI_ANNUAL)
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
                        ->maximumAmount('maximum_amount0')
                        ->minimumAmount('minimum_amount8')
                        ->discount(ApiHelper::deserialize('{"discount_type":"percentage","applies_to_price_ids":["h74gfhdjvn7ujokd","7hfgtgjnbvc3ujkl"],"percentage_discount":0.15}'))
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
            ->basePlan(
                PlanMinifiedBuilder::init()
                    ->id('m2t5akQeh2obwxeU')
                    ->externalPlanId('m2t5akQeh2obwxeU')
                    ->name('Example plan')
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->basePlanId('base_plan_id2')
            ->externalPlanId('external_plan_id0')
            ->netTerms(84)
            ->defaultInvoiceMemo('default_invoice_memo4')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    PaginationMetadataBuilder::init(
        false
    )
        ->nextCursor('next_cursor2')
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build()
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

