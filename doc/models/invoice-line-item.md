
# Invoice Line Item

*This model accepts additional fields of type array.*

## Structure

`InvoiceLineItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `amount` | `string` | Required | The final amount for a line item after all adjustments and pre paid credits have been applied. | getAmount(): string | setAmount(string amount): void |
| `endDate` | `DateTime` | Required | The end date of the range of time applied for this line item's price. | getEndDate(): \DateTime | setEndDate(\DateTime endDate): void |
| `grouping` | `?string` | Required | [DEPRECATED] For configured prices that are split by a grouping key, this will be populated with the key and a value. The `amount` and `subtotal` will be the values for this particular grouping. | getGrouping(): ?string | setGrouping(?string grouping): void |
| `adjustments` | array<[MonetaryUsageDiscountAdjustment](../../doc/models/monetary-usage-discount-adjustment.md)\|Monetary[AmountDiscount](../../doc/models/amount-discount.md)Adjustment\|Monetary[PercentageDiscount](../../doc/models/percentage-discount.md)Adjustment\|MonetaryTiered[PercentageDiscount](../../doc/models/percentage-discount.md)Adjustment\|[MonetaryMinimumAdjustment](../../doc/models/monetary-minimum-adjustment.md)\|[MonetaryMaximumAdjustment](../../doc/models/monetary-maximum-adjustment.md)> | Required | All adjustments applied to the line item in the order they were applied based on invoice calculations (ie. usage discounts -> amount discounts -> percentage discounts -> minimums -> maximums). | getAdjustments(): array | setAdjustments(array adjustments): void |
| `name` | `string` | Required | The name of the price associated with this line item. | getName(): string | setName(string name): void |
| `quantity` | `float` | Required | Either the fixed fee quantity or the usage during the service period. | getQuantity(): float | setQuantity(float quantity): void |
| `startDate` | `DateTime` | Required | The start date of the range of time applied for this line item's price. | getStartDate(): \DateTime | setStartDate(\DateTime startDate): void |
| `subtotal` | `string` | Required | The line amount before any adjustments. | getSubtotal(): string | setSubtotal(string subtotal): void |
| `adjustedSubtotal` | `string` | Required | The line amount after any adjustments and before overage conversion, credits and partial invoicing. | getAdjustedSubtotal(): string | setAdjustedSubtotal(string adjustedSubtotal): void |
| `creditsApplied` | `string` | Required | The number of prepaid credits applied. | getCreditsApplied(): string | setCreditsApplied(string creditsApplied): void |
| `partiallyInvoicedAmount` | `string` | Required | Any amount applied from a partial invoice | getPartiallyInvoicedAmount(): string | setPartiallyInvoicedAmount(string partiallyInvoicedAmount): void |
| `subLineItems` | array<[MatrixSubLineItem](../../doc/models/matrix-sub-line-item.md)\|[TierSubLineItem](../../doc/models/tier-sub-line-item.md)\|[OtherSubLineItem](../../doc/models/other-sub-line-item.md)> | Required | For complex pricing structures, the line item can be broken down further in `sub_line_items`. | getSubLineItems(): array | setSubLineItems(array subLineItems): void |
| `taxAmounts` | [`TaxAmount[]`](../../doc/models/tax-amount.md) | Required | An array of tax rates and their incurred tax amounts. Empty if no tax integration is configured. | getTaxAmounts(): array | setTaxAmounts(array taxAmounts): void |
| `id` | `string` | Required | A unique ID for this line item. | getId(): string | setId(string id): void |
| `price` | [UnitPrice](../../doc/models/unit-price.md)\|[TieredPrice](../../doc/models/tiered-price.md)\|[BulkPrice](../../doc/models/bulk-price.md)\|[BulkWithFiltersPrice](../../doc/models/bulk-with-filters-price.md)\|[PackagePrice](../../doc/models/package-price.md)\|[MatrixPrice](../../doc/models/matrix-price.md)\|[ThresholdTotalAmountPrice](../../doc/models/threshold-total-amount-price.md)\|Tiered[PackagePrice](../../doc/models/package-price.md)\|[TieredWithMinimumPrice](../../doc/models/tiered-with-minimum-price.md)\|Grouped[TieredPrice](../../doc/models/tiered-price.md)\|[TieredPackageWithMinimumPrice](../../doc/models/tiered-package-with-minimum-price.md)\|[PackageWithAllocationPrice](../../doc/models/package-with-allocation-price.md)\|[UnitWithPercentPrice](../../doc/models/unit-with-percent-price.md)\|[MatrixWithAllocationPrice](../../doc/models/matrix-with-allocation-price.md)\|[MatrixWithThresholdDiscountsPrice](../../doc/models/matrix-with-threshold-discounts-price.md)\|[TieredWithProrationPrice](../../doc/models/tiered-with-proration-price.md)\|[UnitWithProrationPrice](../../doc/models/unit-with-proration-price.md)\|[GroupedAllocationPrice](../../doc/models/grouped-allocation-price.md)\|[BulkWithProrationPrice](../../doc/models/bulk-with-proration-price.md)\|[GroupedWithProratedMinimumPrice](../../doc/models/grouped-with-prorated-minimum-price.md)\|[GroupedWithMeteredMinimumPrice](../../doc/models/grouped-with-metered-minimum-price.md)\|[GroupedWithMinMaxThresholdsPrice](../../doc/models/grouped-with-min-max-thresholds-price.md)\|[MatrixWithDisplayNamePrice](../../doc/models/matrix-with-display-name-price.md)\|GroupedTiered[PackagePrice](../../doc/models/package-price.md)\|MaxGroupTiered[PackagePrice](../../doc/models/package-price.md)\|[ScalableMatrixWithUnitPricingPrice](../../doc/models/scalable-matrix-with-unit-pricing-price.md)\|[ScalableMatrixWithTieredPricingPrice](../../doc/models/scalable-matrix-with-tiered-pricing-price.md)\|CumulativeGrouped[BulkPrice](../../doc/models/bulk-price.md)\|Cumulative[GroupedAllocationPrice](../../doc/models/grouped-allocation-price.md)\|[DailyCreditAllowancePrice](../../doc/models/daily-credit-allowance-price.md)\|[MeteredAllowancePrice](../../doc/models/metered-allowance-price.md)\|[MinimumCompositePrice](../../doc/models/minimum-composite-price.md)\|[PercentCompositePrice](../../doc/models/percent-composite-price.md)\|[EventOutputPrice](../../doc/models/event-output-price.md) | Required | The Price resource represents a price that can be billed on a subscription, resulting in a charge on an invoice in<br>the form of an invoice line item. Prices take a quantity and determine an amount to bill.<br><br>Orb supports a few different pricing models out of the box. Each of these models is serialized differently in a<br>given Price object. The model_type field determines the key for the configuration object that is present.<br><br>For more on the types of prices, see [the core concepts documentation](/core-concepts#plan-and-price) | getPrice(): | setPrice( price): void |
| `usageCustomerIds` | `?(string[])` | Required | A list of customer ids that were used to calculate the usage for this line item. | getUsageCustomerIds(): ?array | setUsageCustomerIds(?array usageCustomerIds): void |
| `filter` | `?string` | Required | An additional filter that was used to calculate the usage for this line item. | getFilter(): ?string | setFilter(?string filter): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\InvoiceLineItemBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\MonetaryUsageDiscountAdjustmentBuilder;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\MatrixSubLineItemBuilder;
use ApiReferenceLib\Models\Builders\SubLineItemMatrixConfigBuilder;
use ApiReferenceLib\Models\Builders\SubLineItemGroupingBuilder;
use ApiReferenceLib\Models\Builders\TaxAmountBuilder;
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
use ApiReferenceLib\Models\Builders\LicenseTypeBuilder;
use ApiReferenceLib\Models\Builders\MinimumBuilder;
use ApiReferenceLib\Models\Builders\MaximumBuilder;

$invoiceLineItem = InvoiceLineItemBuilder::init(
    '7.00',
    DateTimeHelper::fromRfc3339DateTimeRequired('2022-02-01T08:00:00+00:00'),
    [
        MonetaryUsageDiscountAdjustmentBuilder::init(
            'id6',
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
            ],
            [
                'applies_to_price_ids4'
            ],
            4.06,
            'amount8'
        )
            ->reason('reason8')
            ->replacesAdjustmentId('replaces_adjustment_id6')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build(),
        MonetaryUsageDiscountAdjustmentBuilder::init(
            'id6',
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
            ],
            [
                'applies_to_price_ids4'
            ],
            4.06,
            'amount8'
        )
            ->reason('reason8')
            ->replacesAdjustmentId('replaces_adjustment_id6')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    'Fixed Fee',
    1,
    DateTimeHelper::fromRfc3339DateTimeRequired('2022-02-01T08:00:00+00:00'),
    '9.00',
    '5.00',
    '6.00',
    '4.00',
    [
        MatrixSubLineItemBuilder::init(
            'amount0',
            'name8',
            98.24,
            SubLineItemMatrixConfigBuilder::init(
                [
                    'dimension_values0'
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        )
            ->grouping(
                SubLineItemGroupingBuilder::init(
                    'key8'
                )
                    ->value('value0')
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->scaledQuantity(83.02)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build(),
        MatrixSubLineItemBuilder::init(
            'amount0',
            'name8',
            98.24,
            SubLineItemMatrixConfigBuilder::init(
                [
                    'dimension_values0'
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        )
            ->grouping(
                SubLineItemGroupingBuilder::init(
                    'key8'
                )
                    ->value('value0')
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->scaledQuantity(83.02)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build(),
        MatrixSubLineItemBuilder::init(
            'amount0',
            'name8',
            98.24,
            SubLineItemMatrixConfigBuilder::init(
                [
                    'dimension_values0'
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        )
            ->grouping(
                SubLineItemGroupingBuilder::init(
                    'key8'
                )
                    ->value('value0')
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->scaledQuantity(83.02)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    [
        TaxAmountBuilder::init(
            'tax_rate_description4',
            'amount8'
        )
            ->taxRatePercentage('tax_rate_percentage0')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    'id6',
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
        ->build()
)
    ->grouping('grouping8')
    ->usageCustomerIds(
        [
            'usage_customer_ids6'
        ]
    )
    ->filter('filter8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

