
# Matrix with Threshold Discounts Price

*This model accepts additional fields of type array.*

## Structure

`MatrixWithThresholdDiscountsPrice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `modelType` | `string` | Required, Constant | The pricing model type<br><br>**Value**: `'matrix_with_threshold_discounts'` | getModelType(): string | setModelType(string modelType): void |
| `matrixWithThresholdDiscountsConfig` | [`MatrixWithThresholdDiscountsConfig1`](../../doc/models/matrix-with-threshold-discounts-config-1.md) | Required | Configuration for matrix_with_threshold_discounts pricing | getMatrixWithThresholdDiscountsConfig(): MatrixWithThresholdDiscountsConfig1 | setMatrixWithThresholdDiscountsConfig(MatrixWithThresholdDiscountsConfig1 matrixWithThresholdDiscountsConfig): void |
| `metadata` | `array<string,string>` | Required | User specified key-value pairs for the resource. If not present, this defaults to an empty dictionary. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): array | setMetadata(array metadata): void |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `externalPriceId` | `?string` | Required | - | getExternalPriceId(): ?string | setExternalPriceId(?string externalPriceId): void |
| `replacesPriceId` | `?string` | Required | The price id this price replaces. This price will take the place of the replaced price in plan version migrations. | getReplacesPriceId(): ?string | setReplacesPriceId(?string replacesPriceId): void |
| `priceType` | [`string(PriceType6)`](../../doc/models/price-type-6.md) | Required | - | getPriceType(): string | setPriceType(string priceType): void |
| `createdAt` | `DateTime` | Required | - | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `cadence` | [`string(Cadence104)`](../../doc/models/cadence-104.md) | Required | - | getCadence(): string | setCadence(string cadence): void |
| `billingMode` | [`string(BillingMode)`](../../doc/models/billing-mode.md) | Required | - | getBillingMode(): string | setBillingMode(string billingMode): void |
| `billingCycleConfiguration` | [`BillingCycleConfiguration`](../../doc/models/billing-cycle-configuration.md) | Required | - | getBillingCycleConfiguration(): BillingCycleConfiguration | setBillingCycleConfiguration(BillingCycleConfiguration billingCycleConfiguration): void |
| `invoicingCycleConfiguration` | [`?BillingCycleConfiguration`](../../doc/models/billing-cycle-configuration.md) | Required | - | getInvoicingCycleConfiguration(): ?BillingCycleConfiguration | setInvoicingCycleConfiguration(?BillingCycleConfiguration invoicingCycleConfiguration): void |
| `billableMetric` | [`?BillableMetricTiny`](../../doc/models/billable-metric-tiny.md) | Required | - | getBillableMetric(): ?BillableMetricTiny | setBillableMetric(?BillableMetricTiny billableMetric): void |
| `dimensionalPriceConfiguration` | [`?DimensionalPriceConfiguration`](../../doc/models/dimensional-price-configuration.md) | Optional | - | getDimensionalPriceConfiguration(): ?DimensionalPriceConfiguration | setDimensionalPriceConfiguration(?DimensionalPriceConfiguration dimensionalPriceConfiguration): void |
| `fixedPriceQuantity` | `?float` | Required | - | getFixedPriceQuantity(): ?float | setFixedPriceQuantity(?float fixedPriceQuantity): void |
| `planPhaseOrder` | `?int` | Required | - | getPlanPhaseOrder(): ?int | setPlanPhaseOrder(?int planPhaseOrder): void |
| `currency` | `string` | Required | - | getCurrency(): string | setCurrency(string currency): void |
| `conversionRate` | `?float` | Required | - | getConversionRate(): ?float | setConversionRate(?float conversionRate): void |
| `conversionRateConfig` | `?array` | Required | - | getConversionRateConfig(): ?array | setConversionRateConfig(?array conversionRateConfig): void |
| `item` | [`ItemSlim`](../../doc/models/item-slim.md) | Required | A minimal representation of an Item containing only the essential identifying information. | getItem(): ItemSlim | setItem(ItemSlim item): void |
| `creditAllocation` | [`?Allocation`](../../doc/models/allocation.md) | Required | - | getCreditAllocation(): ?Allocation | setCreditAllocation(?Allocation creditAllocation): void |
| `compositePriceFilters` | [`?(PriceFilter[])`](../../doc/models/price-filter.md) | Required | - | getCompositePriceFilters(): ?array | setCompositePriceFilters(?array compositePriceFilters): void |
| `invoiceGroupingKey` | `?string` | Required | - | getInvoiceGroupingKey(): ?string | setInvoiceGroupingKey(?string invoiceGroupingKey): void |
| `licenseType` | [`?LicenseType`](../../doc/models/license-type.md) | Optional | - | getLicenseType(): ?LicenseType | setLicenseType(?LicenseType licenseType): void |
| `discount` | `?array` | Required | - | getDiscount(): ?array | setDiscount(?array discount): void |
| `minimum` | [`?Minimum`](../../doc/models/minimum.md) | Required | - | getMinimum(): ?Minimum | setMinimum(?Minimum minimum): void |
| `minimumAmount` | `?string` | Required | - | getMinimumAmount(): ?string | setMinimumAmount(?string minimumAmount): void |
| `maximum` | [`?Maximum`](../../doc/models/maximum.md) | Required | - | getMaximum(): ?Maximum | setMaximum(?Maximum maximum): void |
| `maximumAmount` | `?string` | Required | - | getMaximumAmount(): ?string | setMaximumAmount(?string maximumAmount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MatrixWithThresholdDiscountsPriceBuilder;
use ApiReferenceLib\Models\Builders\MatrixWithThresholdDiscountsConfig1Builder;
use ApiReferenceLib\Models\Builders\MatrixCellBuilder;
use ApiReferenceLib\Models\Builders\ThresholdDiscountGroupBuilder;
use ApiReferenceLib\Models\PriceType6;
use ApiReferenceLib\Utils\DateTimeHelper;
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

$matrixWithThresholdDiscountsPrice = MatrixWithThresholdDiscountsPriceBuilder::init(
    MatrixWithThresholdDiscountsConfig1Builder::init(
        'first_dimension4',
        'default_unit_amount2',
        [
            MatrixCellBuilder::init(
                'first_dimension_value6',
                'unit_amount6'
            )
                ->secondDimensionValue('second_dimension_value4')
                ->build()
        ]
    )
        ->secondDimension('second_dimension2')
        ->thresholdDiscountGroups(
            [
                ThresholdDiscountGroupBuilder::init(
                    'cell_coordinates6',
                    'threshold_amount0',
                    'below_threshold_discount_percentage6',
                    'above_threshold_discount_percentage4'
                )
                    ->description('description2')
                    ->build(),
                ThresholdDiscountGroupBuilder::init(
                    'cell_coordinates6',
                    'threshold_amount0',
                    'below_threshold_discount_percentage6',
                    'above_threshold_discount_percentage4'
                )
                    ->description('description2')
                    ->build()
            ]
        )
        ->build(),
    [
        'key0' => 'metadata7',
        'key1' => 'metadata6',
        'key2' => 'metadata5'
    ],
    'id0',
    'name0',
    PriceType6::COMPOSITE_PRICE,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    Cadence104::ONE_TIME,
    BillingMode::IN_ADVANCE,
    BillingCycleConfigurationBuilder::init(
        52,
        DurationUnit1::DAY
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    'currency0',
    ItemSlimBuilder::init(
        'id2',
        'name2'
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build()
)
    ->externalPriceId('external_price_id6')
    ->replacesPriceId('replaces_price_id4')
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
    ->fixedPriceQuantity(162.9)
    ->planPhaseOrder(196)
    ->conversionRate(9.82)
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
    ->invoiceGroupingKey('invoice_grouping_key2')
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
    ->minimumAmount('minimum_amount2')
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
    ->maximumAmount('maximum_amount6')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

