
# Add Edit Price Interval Params

## Structure

`AddEditPriceIntervalParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `add` | [`?(AddPriceIntervalParams[])`](../../doc/models/add-price-interval-params.md) | Optional | A list of price intervals to add to the subscription. | getAdd(): ?array | setAdd(?array add): void |
| `edit` | [`?(EditPriceIntervalParams[])`](../../doc/models/edit-price-interval-params.md) | Optional | A list of price intervals to edit on the subscription. | getEdit(): ?array | setEdit(?array edit): void |
| `addAdjustments` | [`?(AddAdjustmentIntervalParams[])`](../../doc/models/add-adjustment-interval-params.md) | Optional | A list of adjustments to add to the subscription. | getAddAdjustments(): ?array | setAddAdjustments(?array addAdjustments): void |
| `editAdjustments` | [`?(EditAdjustmentIntervalParams[])`](../../doc/models/edit-adjustment-interval-params.md) | Optional | A list of adjustments to edit on the subscription. | getEditAdjustments(): ?array | setEditAdjustments(?array editAdjustments): void |
| `canDeferBilling` | `?bool` | Optional | If set, the default value to use for added/edited price intervals with an end_date set. | getCanDeferBilling(): ?bool | setCanDeferBilling(?bool canDeferBilling): void |
| `allowInvoiceCreditOrVoid` | `?bool` | Optional | If false, this request will fail if it would void an issued invoice or create a credit note. Consider using this as a safety mechanism if you do not expect existing invoices to be changed.<br><br>**Default**: `true` | getAllowInvoiceCreditOrVoid(): ?bool | setAllowInvoiceCreditOrVoid(?bool allowInvoiceCreditOrVoid): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AddEditPriceIntervalParamsBuilder;
use ApiReferenceLib\Models\Builders\AddPriceIntervalParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\NewFloatingUnitPriceBuilder;
use ApiReferenceLib\Models\Builders\UnitConfigBuilder;
use ApiReferenceLib\Models\Cadence;
use ApiReferenceLib\Models\Builders\NewDimensionalPriceConfigurationBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\PriceIntervalFixedFeeQuantityTransitionParamsBuilder;
use ApiReferenceLib\Models\Builders\EditPriceIntervalParamsBuilder;
use ApiReferenceLib\Models\Builders\AddAdjustmentIntervalParamsBuilder;
use ApiReferenceLib\Models\Builders\EditAdjustmentIntervalParamsBuilder;

$addEditPriceIntervalParams = AddEditPriceIntervalParamsBuilder::init()
    ->add(
        [
            AddPriceIntervalParamsBuilder::init(
                DateTimeHelper::fromSimpleDateRequired('2016-03-13')
            )
                ->usageCustomerIds(
                    [
                        'usage_customer_ids6',
                        'usage_customer_ids7',
                        'usage_customer_ids8'
                    ]
                )
                ->filter('filter8')
                ->priceId('price_id0')
                ->externalPriceId('external_price_id8')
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
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->edit(
        [
            EditPriceIntervalParamsBuilder::init(
                'price_interval_id0'
            )
                ->usageCustomerIds(
                    [
                        'usage_customer_ids6'
                    ]
                )
                ->filter('filter6')
                ->startDate(
                    DateTimeHelper::fromSimpleDateRequired('2016-03-13')
                )
                ->endDate(
                    DateTimeHelper::fromSimpleDateRequired('2016-03-13')
                )
                ->fixedFeeQuantityTransitions(
                    [
                        PriceIntervalFixedFeeQuantityTransitionParamsBuilder::init(
                            72,
                            DateTimeHelper::fromSimpleDateRequired('2016-03-13')
                        )
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build()
                    ]
                )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EditPriceIntervalParamsBuilder::init(
                'price_interval_id0'
            )
                ->usageCustomerIds(
                    [
                        'usage_customer_ids6'
                    ]
                )
                ->filter('filter6')
                ->startDate(
                    DateTimeHelper::fromSimpleDateRequired('2016-03-13')
                )
                ->endDate(
                    DateTimeHelper::fromSimpleDateRequired('2016-03-13')
                )
                ->fixedFeeQuantityTransitions(
                    [
                        PriceIntervalFixedFeeQuantityTransitionParamsBuilder::init(
                            72,
                            DateTimeHelper::fromSimpleDateRequired('2016-03-13')
                        )
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build()
                    ]
                )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EditPriceIntervalParamsBuilder::init(
                'price_interval_id0'
            )
                ->usageCustomerIds(
                    [
                        'usage_customer_ids6'
                    ]
                )
                ->filter('filter6')
                ->startDate(
                    DateTimeHelper::fromSimpleDateRequired('2016-03-13')
                )
                ->endDate(
                    DateTimeHelper::fromSimpleDateRequired('2016-03-13')
                )
                ->fixedFeeQuantityTransitions(
                    [
                        PriceIntervalFixedFeeQuantityTransitionParamsBuilder::init(
                            72,
                            DateTimeHelper::fromSimpleDateRequired('2016-03-13')
                        )
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build()
                    ]
                )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->addAdjustments(
        [
            AddAdjustmentIntervalParamsBuilder::init(
                DateTimeHelper::fromSimpleDateRequired('2016-03-13')
            )
                ->adjustmentId('adjustment_id8')
                ->adjustment(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->endDate(
                    DateTimeHelper::fromSimpleDateRequired('2016-03-13')
                )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->editAdjustments(
        [
            EditAdjustmentIntervalParamsBuilder::init(
                'adjustment_interval_id0'
            )
                ->startDate(
                    DateTimeHelper::fromSimpleDateRequired('2016-03-13')
                )
                ->endDate(
                    DateTimeHelper::fromSimpleDateRequired('2016-03-13')
                )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EditAdjustmentIntervalParamsBuilder::init(
                'adjustment_interval_id0'
            )
                ->startDate(
                    DateTimeHelper::fromSimpleDateRequired('2016-03-13')
                )
                ->endDate(
                    DateTimeHelper::fromSimpleDateRequired('2016-03-13')
                )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->canDeferBilling(false)
    ->allowInvoiceCreditOrVoid(true)
    ->build();
```

