
# Add Price Interval Params

*This model accepts additional fields of type array.*

## Structure

`AddPriceIntervalParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `usageCustomerIds` | `?(string[])` | Optional | A list of customer IDs whose usage events will be aggregated and billed under this subscription. By default, a subscription only considers usage events associated with its attached customer's customer_id. When usage_customer_ids is provided, the subscription includes usage events from the specified customers only. Provided usage_customer_ids must be either the customer for this subscription itself, or any of that customer's children. | getUsageCustomerIds(): ?array | setUsageCustomerIds(?array usageCustomerIds): void |
| `filter` | `?string` | Optional | An additional filter to apply to usage queries. This filter must be expressed as a boolean [computed property](/extensibility/advanced-metrics#computed-properties). If null, usage queries will not include any additional filter. | getFilter(): ?string | setFilter(?string filter): void |
| `priceId` | `?string` | Optional | The id of the price to add to the subscription. | getPriceId(): ?string | setPriceId(?string priceId): void |
| `externalPriceId` | `?string` | Optional | The external price id of the price to add to the subscription. | getExternalPriceId(): ?string | setExternalPriceId(?string externalPriceId): void |
| `price` | [NewFloatingUnitPrice](../../doc/models/new-floating-unit-price.md)\|[NewFloatingTieredPrice](../../doc/models/new-floating-tiered-price.md)\|[NewFloatingBulkPrice](../../doc/models/new-floating-bulk-price.md)\|[NewFloatingBulkWithFiltersPrice](../../doc/models/new-floating-bulk-with-filters-price.md)\|[NewFloatingPackagePrice](../../doc/models/new-floating-package-price.md)\|[NewFloatingMatrixPrice](../../doc/models/new-floating-matrix-price.md)\|[NewFloatingThresholdTotalAmountPrice](../../doc/models/new-floating-threshold-total-amount-price.md)\|[NewFloatingTieredPackagePrice](../../doc/models/new-floating-tiered-package-price.md)\|[NewFloatingTieredWithMinimumPrice](../../doc/models/new-floating-tiered-with-minimum-price.md)\|[NewFloatingGroupedTieredPrice](../../doc/models/new-floating-grouped-tiered-price.md)\|[NewFloatingTieredPackageWithMinimumPrice](../../doc/models/new-floating-tiered-package-with-minimum-price.md)\|[NewFloatingPackageWithAllocationPrice](../../doc/models/new-floating-package-with-allocation-price.md)\|[NewFloatingUnitWithPercentPrice](../../doc/models/new-floating-unit-with-percent-price.md)\|[NewFloatingMatrixWithAllocationPrice](../../doc/models/new-floating-matrix-with-allocation-price.md)\|[NewFloatingMatrixWithThresholdDiscountsPrice](../../doc/models/new-floating-matrix-with-threshold-discounts-price.md)\|[NewFloatingTieredWithProrationPrice](../../doc/models/new-floating-tiered-with-proration-price.md)\|[NewFloatingUnitWithProrationPrice](../../doc/models/new-floating-unit-with-proration-price.md)\|[NewFloatingGroupedAllocationPrice](../../doc/models/new-floating-grouped-allocation-price.md)\|[NewFloatingBulkWithProrationPrice](../../doc/models/new-floating-bulk-with-proration-price.md)\|[NewFloatingGroupedWithProratedMinimumPrice](../../doc/models/new-floating-grouped-with-prorated-minimum-price.md)\|[NewFloatingGroupedWithMeteredMinimumPrice](../../doc/models/new-floating-grouped-with-metered-minimum-price.md)\|[NewFloatingGroupedWithMinMaxThresholdsPrice](../../doc/models/new-floating-grouped-with-min-max-thresholds-price.md)\|[NewFloatingMatrixWithDisplayNamePrice](../../doc/models/new-floating-matrix-with-display-name-price.md)\|[NewFloatingGroupedTieredPackagePrice](../../doc/models/new-floating-grouped-tiered-package-price.md)\|[NewFloatingMaxGroupTieredPackagePrice](../../doc/models/new-floating-max-group-tiered-package-price.md)\|[NewFloatingScalableMatrixWithUnitPricingPrice](../../doc/models/new-floating-scalable-matrix-with-unit-pricing-price.md)\|[NewFloatingScalableMatrixWithTieredPricingPrice](../../doc/models/new-floating-scalable-matrix-with-tiered-pricing-price.md)\|[NewFloatingCumulativeGroupedBulkPrice](../../doc/models/new-floating-cumulative-grouped-bulk-price.md)\|[NewFloatingCumulativeGroupedAllocationPrice](../../doc/models/new-floating-cumulative-grouped-allocation-price.md)\|[NewFloatingDailyCreditAllowancePrice](../../doc/models/new-floating-daily-credit-allowance-price.md)\|[NewFloatingMeteredAllowancePrice](../../doc/models/new-floating-metered-allowance-price.md)\|[NewFloatingMinimumCompositePrice](../../doc/models/new-floating-minimum-composite-price.md)\|[NewFloatingPercentCompositePrice](../../doc/models/new-floating-percent-composite-price.md)\|[NewFloatingEventOutputPrice](../../doc/models/new-floating-event-output-price.md) | Optional | New floating price request body params. | getPrice(): | setPrice( price): void |
| `allocationPrice` | [`?NewAllocationPrice`](../../doc/models/new-allocation-price.md) | Optional | The definition of a new allocation price to create and add to the subscription. | getAllocationPrice(): ?NewAllocationPrice | setAllocationPrice(?NewAllocationPrice allocationPrice): void |
| `startDate` | DateTime\|string([StartOfTerm](../../doc/models/start-of-term.md))\|string([EndOfTerm](../../doc/models/end-of-term.md)) | Required | This is a container for one-of cases. | getStartDate(): | setStartDate( startDate): void |
| `endDate` | DateTime\|string([StartOfTerm](../../doc/models/start-of-term.md))\|string([EndOfTerm](../../doc/models/end-of-term.md))\|null | Optional | This is a container for one-of cases. | getEndDate(): | setEndDate( endDate): void |
| `canDeferBilling` | `?bool` | Optional | If true, an in-arrears price interval ending mid-cycle will defer billing the final line item until the next scheduled invoice. If false, it will be billed on its end date. | getCanDeferBilling(): ?bool | setCanDeferBilling(?bool canDeferBilling): void |
| `fixedFeeQuantityTransitions` | [`?(PriceIntervalFixedFeeQuantityTransitionParams[])`](../../doc/models/price-interval-fixed-fee-quantity-transition-params.md) | Optional | A list of fixed fee quantity transitions to initialize on the price interval. | getFixedFeeQuantityTransitions(): ?array | setFixedFeeQuantityTransitions(?array fixedFeeQuantityTransitions): void |
| `discounts` | `?(array[])` | Optional | A list of discounts to initialize on the price interval. | getDiscounts(): ?array | setDiscounts(?array discounts): void |
| `minimumAmount` | `?float` | Optional | The minimum amount that will be billed for this price interval for a given billing period. | getMinimumAmount(): ?float | setMinimumAmount(?float minimumAmount): void |
| `maximumAmount` | `?float` | Optional | The maximum amount that will be billed for this price interval for a given billing period. | getMaximumAmount(): ?float | setMaximumAmount(?float maximumAmount): void |
| `metricParameterOverrides` | `?array` | Optional | Override values for parameterized billable metric variables. Keys are parameter names, values are the override values (number or string). | getMetricParameterOverrides(): ?array | setMetricParameterOverrides(?array metricParameterOverrides): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AddPriceIntervalParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\NewFloatingUnitPriceBuilder;
use ApiReferenceLib\Models\Builders\UnitConfigBuilder;
use ApiReferenceLib\Models\Cadence;
use ApiReferenceLib\Models\Builders\NewDimensionalPriceConfigurationBuilder;
use ApiReferenceLib\ApiHelper;

$addPriceIntervalParams = AddPriceIntervalParamsBuilder::init(
    DateTimeHelper::fromSimpleDateRequired('2023-05-01')
)
    ->usageCustomerIds(
        [
            'usage_customer_ids6'
        ]
    )
    ->filter('my_property > 100 AND my_other_property = \'bar\'')
    ->priceId('h74gfhdjvn7ujokd')
    ->externalPriceId('external_price_id')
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
    ->endDate(
        
    )
    ->minimumAmount(1.23)
    ->maximumAmount(1.23)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

