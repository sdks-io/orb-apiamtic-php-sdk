
# Price Evaluation Request

*This model accepts additional fields of type array.*

## Structure

`PriceEvaluationRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `priceId` | `?string` | Optional | The ID of a price to evaluate that exists in your Orb account. | getPriceId(): ?string | setPriceId(?string priceId): void |
| `price` | [NewFloatingUnitPrice](../../doc/models/new-floating-unit-price.md)\|[NewFloatingTieredPrice](../../doc/models/new-floating-tiered-price.md)\|[NewFloatingBulkPrice](../../doc/models/new-floating-bulk-price.md)\|[NewFloatingBulkWithFiltersPrice](../../doc/models/new-floating-bulk-with-filters-price.md)\|[NewFloatingPackagePrice](../../doc/models/new-floating-package-price.md)\|[NewFloatingMatrixPrice](../../doc/models/new-floating-matrix-price.md)\|[NewFloatingThresholdTotalAmountPrice](../../doc/models/new-floating-threshold-total-amount-price.md)\|[NewFloatingTieredPackagePrice](../../doc/models/new-floating-tiered-package-price.md)\|[NewFloatingTieredWithMinimumPrice](../../doc/models/new-floating-tiered-with-minimum-price.md)\|[NewFloatingGroupedTieredPrice](../../doc/models/new-floating-grouped-tiered-price.md)\|[NewFloatingTieredPackageWithMinimumPrice](../../doc/models/new-floating-tiered-package-with-minimum-price.md)\|[NewFloatingPackageWithAllocationPrice](../../doc/models/new-floating-package-with-allocation-price.md)\|[NewFloatingUnitWithPercentPrice](../../doc/models/new-floating-unit-with-percent-price.md)\|[NewFloatingMatrixWithAllocationPrice](../../doc/models/new-floating-matrix-with-allocation-price.md)\|[NewFloatingMatrixWithThresholdDiscountsPrice](../../doc/models/new-floating-matrix-with-threshold-discounts-price.md)\|[NewFloatingTieredWithProrationPrice](../../doc/models/new-floating-tiered-with-proration-price.md)\|[NewFloatingUnitWithProrationPrice](../../doc/models/new-floating-unit-with-proration-price.md)\|[NewFloatingGroupedAllocationPrice](../../doc/models/new-floating-grouped-allocation-price.md)\|[NewFloatingBulkWithProrationPrice](../../doc/models/new-floating-bulk-with-proration-price.md)\|[NewFloatingGroupedWithProratedMinimumPrice](../../doc/models/new-floating-grouped-with-prorated-minimum-price.md)\|[NewFloatingGroupedWithMeteredMinimumPrice](../../doc/models/new-floating-grouped-with-metered-minimum-price.md)\|[NewFloatingGroupedWithMinMaxThresholdsPrice](../../doc/models/new-floating-grouped-with-min-max-thresholds-price.md)\|[NewFloatingMatrixWithDisplayNamePrice](../../doc/models/new-floating-matrix-with-display-name-price.md)\|[NewFloatingGroupedTieredPackagePrice](../../doc/models/new-floating-grouped-tiered-package-price.md)\|[NewFloatingMaxGroupTieredPackagePrice](../../doc/models/new-floating-max-group-tiered-package-price.md)\|[NewFloatingScalableMatrixWithUnitPricingPrice](../../doc/models/new-floating-scalable-matrix-with-unit-pricing-price.md)\|[NewFloatingScalableMatrixWithTieredPricingPrice](../../doc/models/new-floating-scalable-matrix-with-tiered-pricing-price.md)\|[NewFloatingCumulativeGroupedBulkPrice](../../doc/models/new-floating-cumulative-grouped-bulk-price.md)\|[NewFloatingCumulativeGroupedAllocationPrice](../../doc/models/new-floating-cumulative-grouped-allocation-price.md)\|[NewFloatingDailyCreditAllowancePrice](../../doc/models/new-floating-daily-credit-allowance-price.md)\|[NewFloatingMeteredAllowancePrice](../../doc/models/new-floating-metered-allowance-price.md)\|[NewFloatingMinimumCompositePrice](../../doc/models/new-floating-minimum-composite-price.md)\|[NewFloatingPercentCompositePrice](../../doc/models/new-floating-percent-composite-price.md)\|[NewFloatingEventOutputPrice](../../doc/models/new-floating-event-output-price.md) | Optional | New floating price request body params. | getPrice(): | setPrice( price): void |
| `externalPriceId` | `?string` | Optional | The external ID of a price to evaluate that exists in your Orb account. | getExternalPriceId(): ?string | setExternalPriceId(?string externalPriceId): void |
| `filter` | `?string` | Optional | A boolean [computed property](/extensibility/advanced-metrics#computed-properties) used to filter the underlying billable metric | getFilter(): ?string | setFilter(?string filter): void |
| `groupingKeys` | `?(string[])` | Optional | Properties (or [computed properties](/extensibility/advanced-metrics#computed-properties)) used to group the underlying billable metric | getGroupingKeys(): ?array | setGroupingKeys(?array groupingKeys): void |
| `metricParameterOverrides` | `?array` | Optional | Optional overrides for parameterized billable metric parameters. If the metric has parameter definitions and no overrides are provided, defaults will be used. | getMetricParameterOverrides(): ?array | setMetricParameterOverrides(?array metricParameterOverrides): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PriceEvaluationRequestBuilder;
use ApiReferenceLib\Models\Builders\NewFloatingUnitPriceBuilder;
use ApiReferenceLib\Models\Builders\UnitConfigBuilder;
use ApiReferenceLib\Models\Cadence;
use ApiReferenceLib\Models\Builders\NewDimensionalPriceConfigurationBuilder;
use ApiReferenceLib\ApiHelper;

$priceEvaluationRequest = PriceEvaluationRequestBuilder::init()
    ->priceId('price_id0')
    ->price(
        NewFloatingUnitPriceBuilder::init(
            UnitConfigBuilder::init(
                'unit_amount6'
            )
                ->prorated(false)
                ->build(),
            'name4',
            'item_id4',
            Cadence::ONE_TIME,
            'currency4'
        )
            ->metadata(
                [
                    'key0' => 'metadata1',
                    'key1' => 'metadata0'
                ]
            )
            ->externalPriceId('external_price_id0')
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
            ->licenseTypeId('license_type_id8')
            ->billableMetricId('billable_metric_id4')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->externalPriceId('external_price_id8')
    ->filter('my_numeric_property > 100 AND my_other_property = \'bar\'')
    ->groupingKeys(
        [
            'case when my_event_type = \'foo\' then true else false end'
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

