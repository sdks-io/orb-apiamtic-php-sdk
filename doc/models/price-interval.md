
# Price Interval

The Price Interval resource represents a period of time for which a price will bill on a subscription. A
subscription’s price intervals define its billing behavior.

*This model accepts additional fields of type array.*

## Structure

`PriceInterval`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `startDate` | `DateTime` | Required | The start date of the price interval. This is the date that Orb starts billing for this price. | getStartDate(): \DateTime | setStartDate(\DateTime startDate): void |
| `endDate` | `?DateTime` | Required | The end date of the price interval. This is the date that Orb stops billing for this price. | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `price` | [UnitPrice](../../doc/models/unit-price.md)\|[TieredPrice](../../doc/models/tiered-price.md)\|[BulkPrice](../../doc/models/bulk-price.md)\|[BulkWithFiltersPrice](../../doc/models/bulk-with-filters-price.md)\|[PackagePrice](../../doc/models/package-price.md)\|[MatrixPrice](../../doc/models/matrix-price.md)\|[ThresholdTotalAmountPrice](../../doc/models/threshold-total-amount-price.md)\|Tiered[PackagePrice](../../doc/models/package-price.md)\|[TieredWithMinimumPrice](../../doc/models/tiered-with-minimum-price.md)\|Grouped[TieredPrice](../../doc/models/tiered-price.md)\|[TieredPackageWithMinimumPrice](../../doc/models/tiered-package-with-minimum-price.md)\|[PackageWithAllocationPrice](../../doc/models/package-with-allocation-price.md)\|[UnitWithPercentPrice](../../doc/models/unit-with-percent-price.md)\|[MatrixWithAllocationPrice](../../doc/models/matrix-with-allocation-price.md)\|[MatrixWithThresholdDiscountsPrice](../../doc/models/matrix-with-threshold-discounts-price.md)\|[TieredWithProrationPrice](../../doc/models/tiered-with-proration-price.md)\|[UnitWithProrationPrice](../../doc/models/unit-with-proration-price.md)\|[GroupedAllocationPrice](../../doc/models/grouped-allocation-price.md)\|[BulkWithProrationPrice](../../doc/models/bulk-with-proration-price.md)\|[GroupedWithProratedMinimumPrice](../../doc/models/grouped-with-prorated-minimum-price.md)\|[GroupedWithMeteredMinimumPrice](../../doc/models/grouped-with-metered-minimum-price.md)\|[GroupedWithMinMaxThresholdsPrice](../../doc/models/grouped-with-min-max-thresholds-price.md)\|[MatrixWithDisplayNamePrice](../../doc/models/matrix-with-display-name-price.md)\|GroupedTiered[PackagePrice](../../doc/models/package-price.md)\|MaxGroupTiered[PackagePrice](../../doc/models/package-price.md)\|[ScalableMatrixWithUnitPricingPrice](../../doc/models/scalable-matrix-with-unit-pricing-price.md)\|[ScalableMatrixWithTieredPricingPrice](../../doc/models/scalable-matrix-with-tiered-pricing-price.md)\|CumulativeGrouped[BulkPrice](../../doc/models/bulk-price.md)\|Cumulative[GroupedAllocationPrice](../../doc/models/grouped-allocation-price.md)\|[DailyCreditAllowancePrice](../../doc/models/daily-credit-allowance-price.md)\|[MeteredAllowancePrice](../../doc/models/metered-allowance-price.md)\|[MinimumCompositePrice](../../doc/models/minimum-composite-price.md)\|[PercentCompositePrice](../../doc/models/percent-composite-price.md)\|[EventOutputPrice](../../doc/models/event-output-price.md) | Required | The Price resource represents a price that can be billed on a subscription, resulting in a charge on an invoice in<br>the form of an invoice line item. Prices take a quantity and determine an amount to bill.<br><br>Orb supports a few different pricing models out of the box. Each of these models is serialized differently in a<br>given Price object. The model_type field determines the key for the configuration object that is present.<br><br>For more on the types of prices, see [the core concepts documentation](/core-concepts#plan-and-price) | getPrice(): | setPrice( price): void |
| `billingCycleDay` | `int` | Required | The day of the month that Orb bills for this price | getBillingCycleDay(): int | setBillingCycleDay(int billingCycleDay): void |
| `canDeferBilling` | `bool` | Required | For in-arrears prices. If true, and the price interval ends mid-cycle, the final line item will be deferred to the next scheduled invoice instead of being billed mid-cycle. | getCanDeferBilling(): bool | setCanDeferBilling(bool canDeferBilling): void |
| `fixedFeeQuantityTransitions` | [`?(FixedFeeQuantityTransition[])`](../../doc/models/fixed-fee-quantity-transition.md) | Required | The fixed fee quantity transitions for this price interval. This is only relevant for fixed fees. | getFixedFeeQuantityTransitions(): ?array | setFixedFeeQuantityTransitions(?array fixedFeeQuantityTransitions): void |
| `currentBillingPeriodStartDate` | `?DateTime` | Required | The start date of the current billing period. This is an inclusive timestamp; the instant returned is exactly the beginning of the billing period. Set to null if this price interval is not currently active. | getCurrentBillingPeriodStartDate(): ?\DateTime | setCurrentBillingPeriodStartDate(?\DateTime currentBillingPeriodStartDate): void |
| `currentBillingPeriodEndDate` | `?DateTime` | Required | The end of the current billing period. This is an exclusive timestamp, such that the instant returned is exactly the end of the billing period. Set to null if this price interval is not currently active. | getCurrentBillingPeriodEndDate(): ?\DateTime | setCurrentBillingPeriodEndDate(?\DateTime currentBillingPeriodEndDate): void |
| `filter` | `?string` | Required | An additional filter to apply to usage queries. | getFilter(): ?string | setFilter(?string filter): void |
| `usageCustomerIds` | `?(string[])` | Required | A list of customer IDs whose usage events will be aggregated and billed under this price interval. | getUsageCustomerIds(): ?array | setUsageCustomerIds(?array usageCustomerIds): void |
| `metricParameterOverrides` | `?array` | Optional | Override values for parameterized billable metric variables. Keys are parameter names, values are the override values. | getMetricParameterOverrides(): ?array | setMetricParameterOverrides(?array metricParameterOverrides): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PriceIntervalBuilder;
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
use ApiReferenceLib\Models\Builders\FixedFeeQuantityTransitionBuilder;

$priceInterval = PriceIntervalBuilder::init(
    'id0',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
    202,
    false
)
    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->fixedFeeQuantityTransitions(
        [
            FixedFeeQuantityTransitionBuilder::init(
                'price_id6',
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                72
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->currentBillingPeriodStartDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->currentBillingPeriodEndDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->filter('filter6')
    ->usageCustomerIds(
        [
            'usage_customer_ids6',
            'usage_customer_ids5'
        ]
    )
    ->metricParameterOverrides(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

