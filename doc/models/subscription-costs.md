
# Subscription Costs

*This model accepts additional fields of type array.*

## Structure

`SubscriptionCosts`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`AggregatedCost[]`](../../doc/models/aggregated-cost.md) | Required | - | getData(): array | setData(array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\SubscriptionCostsBuilder;
use ApiReferenceLib\Models\Builders\AggregatedCostBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\PerPriceCostBuilder;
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

$subscriptionCosts = SubscriptionCostsBuilder::init(
    [
        AggregatedCostBuilder::init(
            'subtotal6',
            'total0',
            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
            [
                PerPriceCostBuilder::init(
                    'subtotal2',
                    'total6',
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
                        ->conversionRateConfig(ApiHelper::deserialize('{"conversion_rate_type":"unit","unit_config":null}'))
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
                        ->discount(ApiHelper::deserialize('{"discount_type":"percentage","applies_to_price_ids":["h74gfhdjvn7ujokd","7hfgtgjnbvc3ujkl"],"percentage_discount":0.15}'))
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
                    'price_id8'
                )
                    ->quantity(166.1)
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            ]
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

