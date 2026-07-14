
# Subscription Change Response

A subscription change represents a desired new subscription / pending change to an existing subscription. It
is a way to first preview the effects on the subscription as well as any changes/creation of invoices
(see `subscription.changed_resources`).

*This model accepts additional fields of type array.*

## Structure

`SubscriptionChangeResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `status` | [`string(Status12)`](../../doc/models/status-12.md) | Required | - | getStatus(): string | setStatus(string status): void |
| `appliedAt` | `?DateTime` | Optional | When this change was applied. | getAppliedAt(): ?\DateTime | setAppliedAt(?\DateTime appliedAt): void |
| `cancelledAt` | `?DateTime` | Optional | When this change was cancelled. | getCancelledAt(): ?\DateTime | setCancelledAt(?\DateTime cancelledAt): void |
| `expirationTime` | `DateTime` | Required | Subscription change will be cancelled at this time and can no longer be applied. | getExpirationTime(): \DateTime | setExpirationTime(\DateTime expirationTime): void |
| `subscription` | [`?MutatedSubscription`](../../doc/models/mutated-subscription.md) | Required | - | getSubscription(): ?MutatedSubscription | setSubscription(?MutatedSubscription subscription): void |
| `changeType` | `string` | Required | The type of change (e.g., 'schedule_plan_change', 'create_subscription'). | getChangeType(): string | setChangeType(string changeType): void |
| `effectiveDate` | `?DateTime` | Optional | When this change will take effect. | getEffectiveDate(): ?\DateTime | setEffectiveDate(?\DateTime effectiveDate): void |
| `changeOption` | `?string` | Optional | How the change is scheduled (e.g., 'immediate', 'end_of_subscription_term', 'requested_date'). | getChangeOption(): ?string | setChangeOption(?string changeOption): void |
| `planId` | `?string` | Optional | The target plan ID for plan changes. | getPlanId(): ?string | setPlanId(?string planId): void |
| `billingCycleAlignment` | `?string` | Optional | Billing cycle alignment for plan changes. | getBillingCycleAlignment(): ?string | setBillingCycleAlignment(?string billingCycleAlignment): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\SubscriptionChangeResponseBuilder;
use ApiReferenceLib\Models\Status12;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\MutatedSubscriptionBuilder;
use ApiReferenceLib\Models\Builders\CustomerBuilder;
use ApiReferenceLib\Models\Builders\CustomerHierarchy2Builder;
use ApiReferenceLib\Models\Builders\CustomerMinifiedBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\PaymentProvider1;
use ApiReferenceLib\Models\Builders\AddressBuilder;
use ApiReferenceLib\Models\Builders\CustomerTaxIdBuilder;
use ApiReferenceLib\Models\Country;
use ApiReferenceLib\Models\Type5;
use ApiReferenceLib\Models\Builders\AccountingSyncConfigurationBuilder;
use ApiReferenceLib\Models\Builders\AccountingProviderBuilder;
use ApiReferenceLib\Models\ProviderType;
use ApiReferenceLib\Models\Builders\ReportingConfigurationBuilder;
use ApiReferenceLib\Models\Builders\PaymentConfigurationBuilder;
use ApiReferenceLib\Models\Builders\PaymentConfigurationItemBuilder;
use ApiReferenceLib\Models\Builders\PaymentMethodBuilder;
use ApiReferenceLib\Models\PaymentMethodType;
use ApiReferenceLib\Models\Status13;
use ApiReferenceLib\Models\Builders\SubscriptionTrialInfoBuilder;
use ApiReferenceLib\Models\Builders\FixedFeeQuantityScheduleEntryBuilder;
use ApiReferenceLib\Models\Builders\BillingCycleAnchorConfigurationBuilder;
use ApiReferenceLib\Models\Builders\PriceIntervalBuilder;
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
use ApiReferenceLib\Models\Builders\FixedFeeQuantityTransitionBuilder;
use ApiReferenceLib\Models\Builders\AdjustmentIntervalBuilder;
use ApiReferenceLib\Models\Builders\PlanPhaseUsageDiscountAdjustmentBuilder;
use ApiReferenceLib\Models\Builders\AmountDiscountIntervalBuilder;
use ApiReferenceLib\Models\Builders\MinimumIntervalBuilder;
use ApiReferenceLib\Models\Builders\MaximumIntervalBuilder;
use ApiReferenceLib\Models\Builders\PlanBuilder;
use ApiReferenceLib\Models\Status;
use ApiReferenceLib\Models\Builders\ProductBuilder;
use ApiReferenceLib\Models\Builders\TrialConfigBuilder;
use ApiReferenceLib\Models\Builders\PlanPhaseBuilder;
use ApiReferenceLib\Models\DurationUnit3;
use ApiReferenceLib\Models\Builders\PlanMinifiedBuilder;
use ApiReferenceLib\Models\Builders\CouponRedemptionBuilder;
use ApiReferenceLib\Models\Builders\SubscriptionChangeMinifiedBuilder;
use ApiReferenceLib\Models\Builders\ChangedSubscriptionResourcesBuilder;
use ApiReferenceLib\Models\Builders\CreditNoteBuilder;
use ApiReferenceLib\Models\Type3;
use ApiReferenceLib\Models\Builders\CreditNoteLineItemBuilder;
use ApiReferenceLib\Models\Builders\TaxAmountBuilder;
use ApiReferenceLib\Models\Builders\CreditNoteLineItemDiscountBuilder;
use ApiReferenceLib\Models\Reason;
use ApiReferenceLib\Models\Builders\CreditNoteDiscountBuilder;
use ApiReferenceLib\Models\Builders\CreditNoteDiscountAppliesToPriceBuilder;
use ApiReferenceLib\Models\Builders\CreatedInvoiceBuilder;
use ApiReferenceLib\Models\Builders\AutoCollectionBuilder;
use ApiReferenceLib\Models\Builders\CustomerBalanceTransactionBuilder;
use ApiReferenceLib\Models\Action;
use ApiReferenceLib\Models\Type4;
use ApiReferenceLib\Models\Builders\InvoiceTinyBuilder;
use ApiReferenceLib\Models\Builders\CreditNoteTinyBuilder;
use ApiReferenceLib\Models\Status1;
use ApiReferenceLib\Models\InvoiceSource;
use ApiReferenceLib\Models\Builders\CreditNoteSummaryBuilder;
use ApiReferenceLib\Models\Builders\PaymentAttemptBuilder;
use ApiReferenceLib\Models\PaymentProvider;
use ApiReferenceLib\Models\Builders\PercentageDiscountBuilder;
use ApiReferenceLib\Models\Builders\InvoiceLineItemBuilder;
use ApiReferenceLib\Models\Builders\MonetaryUsageDiscountAdjustmentBuilder;
use ApiReferenceLib\Models\Builders\MatrixSubLineItemBuilder;
use ApiReferenceLib\Models\Builders\SubLineItemMatrixConfigBuilder;
use ApiReferenceLib\Models\Builders\SubLineItemGroupingBuilder;
use ApiReferenceLib\Models\Builders\SubscriptionMinifiedBuilder;
use ApiReferenceLib\Models\Builders\InvoiceBuilder;

$subscriptionChangeResponse = SubscriptionChangeResponseBuilder::init(
    'id2',
    Status12::CANCELLED,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    'change_type4'
)
    ->appliedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->cancelledAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->subscription(
        MutatedSubscriptionBuilder::init(
            [
                'key0' => 'metadata1',
                'key1' => 'metadata0',
                'key2' => 'metadata9'
            ],
            'id4',
            CustomerBuilder::init(
                [
                    'key0' => 'metadata3'
                ],
                'id0',
                'name0',
                'email6',
                'timezone0',
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                'balance4',
                false,
                false,
                [
                    'additional_emails7',
                    'additional_emails8',
                    'additional_emails9'
                ],
                CustomerHierarchy2Builder::init(
                    [
                        CustomerMinifiedBuilder::init(
                            'id8'
                        )
                            ->externalCustomerId('external_customer_id4')
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build()
                    ]
                )
                    ->parent(
                        CustomerMinifiedBuilder::init(
                            'id0'
                        )
                            ->externalCustomerId('external_customer_id6')
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build()
                    )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
                ->externalCustomerId('external_customer_id6')
                ->paymentProviderId('payment_provider_id0')
                ->paymentProvider(PaymentProvider1::NETSUITE)
                ->shippingAddress(
                    AddressBuilder::init()
                        ->line1('line12')
                        ->line2('line24')
                        ->city('city0')
                        ->state('state6')
                        ->postalCode('postal_code2')
                        ->country('country4')
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                )
                ->billingAddress(
                    AddressBuilder::init()
                        ->line1('line10')
                        ->line2('line22')
                        ->city('city2')
                        ->state('state6')
                        ->postalCode('postal_code0')
                        ->country('country2')
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                )
                ->currency('currency0')
                ->taxId(
                    CustomerTaxIdBuilder::init(
                        Country::SV,
                        Type5::CR_TIN,
                        'value2'
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                )
                ->exemptFromAutomatedTax(false)
                ->autoIssuance(false)
                ->portalUrl('portal_url6')
                ->accountingSyncConfiguration(
                    AccountingSyncConfigurationBuilder::init(
                        false,
                        [
                            AccountingProviderBuilder::init(
                                ProviderType::QUICKBOOKS
                            )
                                ->externalProviderId('external_provider_id8')
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            AccountingProviderBuilder::init(
                                ProviderType::QUICKBOOKS
                            )
                                ->externalProviderId('external_provider_id8')
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build()
                        ]
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                )
                ->reportingConfiguration(
                    ReportingConfigurationBuilder::init(
                        false
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                )
                ->paymentConfiguration(
                    PaymentConfigurationBuilder::init()
                        ->paymentProviders(
                            [
                                null,
                                PaymentConfigurationItemBuilder::init()->build(),
                                PaymentConfigurationItemBuilder::init()->build()
                            ]
                        )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                )
                ->defaultPaymentMethod(
                    PaymentMethodBuilder::init(
                        'id0',
                        PaymentMethodType::CRYPTO,
                        'external_payment_method_id0',
                        'customer_id8',
                        false,
                        DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                    )
                        ->providerType('provider_type8')
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                )
                ->automaticTaxEnabled(false)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            'name4',
            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
            Status13::ENDED,
            SubscriptionTrialInfoBuilder::init()
                ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            [
                FixedFeeQuantityScheduleEntryBuilder::init(
                    'price_id6',
                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                    237.68
                )
                    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            ],
            210,
            31,
            BillingCycleAnchorConfigurationBuilder::init(
                31
            )
                ->month(12)
                ->year(72)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            [
                PriceIntervalBuilder::init(
                    'id4',
                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                    UnitPriceBuilder::init(
                        UnitConfigBuilder::init(
                            ''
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
                                '',
                                [
                                    null
                                ],
                                []
                            )->build()
                        )
                        ->minimumAmount('minimum_amount6')
                        ->maximum(
                            MaximumBuilder::init(
                                '',
                                [
                                    null
                                ],
                                []
                            )->build()
                        )
                        ->maximumAmount('maximum_amount8')
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build(),
                    114,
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
                    ->filter('filter0')
                    ->usageCustomerIds(
                        [
                            'usage_customer_ids2',
                            'usage_customer_ids1',
                            'usage_customer_ids0'
                        ]
                    )
                    ->metricParameterOverrides(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            ],
            [
                AdjustmentIntervalBuilder::init(
                    'id0',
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
                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                    [
                        'applies_to_price_interval_ids8',
                        'applies_to_price_interval_ids7',
                        'applies_to_price_interval_ids6'
                    ]
                )
                    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            ],
            [
                AmountDiscountIntervalBuilder::init(
                    'amount_discount8',
                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
                    ],
                    [
                        'applies_to_price_interval_ids2'
                    ]
                )
                    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build(),
                AmountDiscountIntervalBuilder::init(
                    'amount_discount8',
                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
                    ],
                    [
                        'applies_to_price_interval_ids2'
                    ]
                )
                    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            ],
            [
                MinimumIntervalBuilder::init(
                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
                        'applies_to_price_interval_ids8',
                        'applies_to_price_interval_ids7'
                    ],
                    'minimum_amount2'
                )
                    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            ],
            [
                MaximumIntervalBuilder::init(
                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
                        'applies_to_price_interval_ids6',
                        'applies_to_price_interval_ids5',
                        'applies_to_price_interval_ids4'
                    ],
                    'maximum_amount4'
                )
                    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            ]
        )
            ->plan(
                PlanBuilder::init(
                    [
                        'key0' => 'metadata9',
                        'key1' => 'metadata0',
                        'key2' => 'metadata1'
                    ],
                    'id4',
                    'name4',
                    'description4',
                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                    Status::DRAFT,
                    ProductBuilder::init(
                        DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                        'id0',
                        'name0'
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build(),
                    150,
                    TrialConfigBuilder::init()
                        ->trialPeriod(252)
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build(),
                    'currency4',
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
                            ->build()
                    ]
                )
                    ->maximumAmount('maximum_amount0')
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
                    ->basePlanId('base_plan_id6')
                    ->externalPlanId('external_plan_id4')
                    ->netTerms(124)
                    ->defaultInvoiceMemo('default_invoice_memo8')
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
            ->currentBillingPeriodStartDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
            ->currentBillingPeriodEndDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
            ->activePlanPhaseOrder(16)
            ->defaultInvoiceMemo('default_invoice_memo8')
            ->autoCollection(false)
            ->autoIssuance(false)
            ->redeemedCoupon(
                CouponRedemptionBuilder::init(
                    'coupon_id6',
                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                )
                    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->invoicingThreshold('invoicing_threshold4')
            ->pendingSubscriptionChange(
                SubscriptionChangeMinifiedBuilder::init(
                    'id8'
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->changedResources(
                ChangedSubscriptionResourcesBuilder::init(
                    [
                        CreditNoteBuilder::init(
                            'id4',
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                            'credit_note_number2',
                            'invoice_id4',
                            Type3::REFUND,
                            'subtotal2',
                            'total6',
                            CustomerMinifiedBuilder::init(
                                'id0'
                            )
                                ->externalCustomerId('external_customer_id6')
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            [
                                CreditNoteLineItemBuilder::init(
                                    'id8',
                                    'name8',
                                    'subtotal8',
                                    'amount0',
                                    [
                                        TaxAmountBuilder::init(
                                            'tax_rate_description4',
                                            'amount8'
                                        )
                                            ->taxRatePercentage('tax_rate_percentage0')
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    ],
                                    'item_id8'
                                )
                                    ->quantity(70.14)
                                    ->discounts(
                                        [
                                            null,
                                            CreditNoteLineItemDiscountBuilder::init(
                                                '',
                                                '',
                                                0.0,
                                                '',
                                                []
                                            )->build()
                                        ]
                                    )
                                    ->startTimeInclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->endTimeExclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                CreditNoteLineItemBuilder::init(
                                    'id8',
                                    'name8',
                                    'subtotal8',
                                    'amount0',
                                    [
                                        TaxAmountBuilder::init(
                                            'tax_rate_description4',
                                            'amount8'
                                        )
                                            ->taxRatePercentage('tax_rate_percentage0')
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    ],
                                    'item_id8'
                                )
                                    ->quantity(70.14)
                                    ->discounts(
                                        [
                                            null,
                                            CreditNoteLineItemDiscountBuilder::init(
                                                '',
                                                '',
                                                0.0,
                                                '',
                                                []
                                            )->build()
                                        ]
                                    )
                                    ->startTimeInclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->endTimeExclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ]
                        )
                            ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->memo('memo8')
                            ->reason(Reason::ENUM_ORDER_CHANGE)
                            ->creditNotePdf('credit_note_pdf0')
                            ->minimumAmountRefunded('minimum_amount_refunded6')
                            ->discounts(
                                [
                                    null
                                ]
                            )
                            ->maximumAmountAdjustment(
                                CreditNoteDiscountBuilder::init(
                                    144.34,
                                    'amount_applied8'
                                )
                                    ->reason('reason2')
                                    ->appliesToPrices(
                                        [
                                            CreditNoteDiscountAppliesToPriceBuilder::init(
                                                'id6',
                                                'name6'
                                            )
                                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                                ->build()
                                        ]
                                    )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build(),
                        CreditNoteBuilder::init(
                            'id4',
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                            'credit_note_number2',
                            'invoice_id4',
                            Type3::REFUND,
                            'subtotal2',
                            'total6',
                            CustomerMinifiedBuilder::init(
                                'id0'
                            )
                                ->externalCustomerId('external_customer_id6')
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            [
                                CreditNoteLineItemBuilder::init(
                                    'id8',
                                    'name8',
                                    'subtotal8',
                                    'amount0',
                                    [
                                        TaxAmountBuilder::init(
                                            'tax_rate_description4',
                                            'amount8'
                                        )
                                            ->taxRatePercentage('tax_rate_percentage0')
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    ],
                                    'item_id8'
                                )
                                    ->quantity(70.14)
                                    ->discounts(
                                        [
                                            null,
                                            CreditNoteLineItemDiscountBuilder::init(
                                                '',
                                                '',
                                                0.0,
                                                '',
                                                []
                                            )->build()
                                        ]
                                    )
                                    ->startTimeInclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->endTimeExclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                CreditNoteLineItemBuilder::init(
                                    'id8',
                                    'name8',
                                    'subtotal8',
                                    'amount0',
                                    [
                                        TaxAmountBuilder::init(
                                            'tax_rate_description4',
                                            'amount8'
                                        )
                                            ->taxRatePercentage('tax_rate_percentage0')
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    ],
                                    'item_id8'
                                )
                                    ->quantity(70.14)
                                    ->discounts(
                                        [
                                            null,
                                            CreditNoteLineItemDiscountBuilder::init(
                                                '',
                                                '',
                                                0.0,
                                                '',
                                                []
                                            )->build()
                                        ]
                                    )
                                    ->startTimeInclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->endTimeExclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ]
                        )
                            ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->memo('memo8')
                            ->reason(Reason::ENUM_ORDER_CHANGE)
                            ->creditNotePdf('credit_note_pdf0')
                            ->minimumAmountRefunded('minimum_amount_refunded6')
                            ->discounts(
                                [
                                    null
                                ]
                            )
                            ->maximumAmountAdjustment(
                                CreditNoteDiscountBuilder::init(
                                    144.34,
                                    'amount_applied8'
                                )
                                    ->reason('reason2')
                                    ->appliesToPrices(
                                        [
                                            CreditNoteDiscountAppliesToPriceBuilder::init(
                                                'id6',
                                                'name6'
                                            )
                                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                                ->build()
                                        ]
                                    )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build(),
                        CreditNoteBuilder::init(
                            'id4',
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                            'credit_note_number2',
                            'invoice_id4',
                            Type3::REFUND,
                            'subtotal2',
                            'total6',
                            CustomerMinifiedBuilder::init(
                                'id0'
                            )
                                ->externalCustomerId('external_customer_id6')
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            [
                                CreditNoteLineItemBuilder::init(
                                    'id8',
                                    'name8',
                                    'subtotal8',
                                    'amount0',
                                    [
                                        TaxAmountBuilder::init(
                                            'tax_rate_description4',
                                            'amount8'
                                        )
                                            ->taxRatePercentage('tax_rate_percentage0')
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    ],
                                    'item_id8'
                                )
                                    ->quantity(70.14)
                                    ->discounts(
                                        [
                                            null,
                                            CreditNoteLineItemDiscountBuilder::init(
                                                '',
                                                '',
                                                0.0,
                                                '',
                                                []
                                            )->build()
                                        ]
                                    )
                                    ->startTimeInclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->endTimeExclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                CreditNoteLineItemBuilder::init(
                                    'id8',
                                    'name8',
                                    'subtotal8',
                                    'amount0',
                                    [
                                        TaxAmountBuilder::init(
                                            'tax_rate_description4',
                                            'amount8'
                                        )
                                            ->taxRatePercentage('tax_rate_percentage0')
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    ],
                                    'item_id8'
                                )
                                    ->quantity(70.14)
                                    ->discounts(
                                        [
                                            null,
                                            CreditNoteLineItemDiscountBuilder::init(
                                                '',
                                                '',
                                                0.0,
                                                '',
                                                []
                                            )->build()
                                        ]
                                    )
                                    ->startTimeInclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->endTimeExclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ]
                        )
                            ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->memo('memo8')
                            ->reason(Reason::ENUM_ORDER_CHANGE)
                            ->creditNotePdf('credit_note_pdf0')
                            ->minimumAmountRefunded('minimum_amount_refunded6')
                            ->discounts(
                                [
                                    null
                                ]
                            )
                            ->maximumAmountAdjustment(
                                CreditNoteDiscountBuilder::init(
                                    144.34,
                                    'amount_applied8'
                                )
                                    ->reason('reason2')
                                    ->appliesToPrices(
                                        [
                                            CreditNoteDiscountAppliesToPriceBuilder::init(
                                                'id6',
                                                'name6'
                                            )
                                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                                ->build()
                                        ]
                                    )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build()
                    ],
                    [
                        CreditNoteBuilder::init(
                            'id8',
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                            'credit_note_number8',
                            'invoice_id8',
                            Type3::REFUND,
                            'subtotal8',
                            'total2',
                            CustomerMinifiedBuilder::init(
                                'id0'
                            )
                                ->externalCustomerId('external_customer_id6')
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            [
                                CreditNoteLineItemBuilder::init(
                                    'id8',
                                    'name8',
                                    'subtotal8',
                                    'amount0',
                                    [
                                        TaxAmountBuilder::init(
                                            'tax_rate_description4',
                                            'amount8'
                                        )
                                            ->taxRatePercentage('tax_rate_percentage0')
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    ],
                                    'item_id8'
                                )
                                    ->quantity(70.14)
                                    ->discounts(
                                        [
                                            null,
                                            CreditNoteLineItemDiscountBuilder::init(
                                                '',
                                                '',
                                                0.0,
                                                '',
                                                []
                                            )->build()
                                        ]
                                    )
                                    ->startTimeInclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->endTimeExclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                CreditNoteLineItemBuilder::init(
                                    'id8',
                                    'name8',
                                    'subtotal8',
                                    'amount0',
                                    [
                                        TaxAmountBuilder::init(
                                            'tax_rate_description4',
                                            'amount8'
                                        )
                                            ->taxRatePercentage('tax_rate_percentage0')
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    ],
                                    'item_id8'
                                )
                                    ->quantity(70.14)
                                    ->discounts(
                                        [
                                            null,
                                            CreditNoteLineItemDiscountBuilder::init(
                                                '',
                                                '',
                                                0.0,
                                                '',
                                                []
                                            )->build()
                                        ]
                                    )
                                    ->startTimeInclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->endTimeExclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                CreditNoteLineItemBuilder::init(
                                    'id8',
                                    'name8',
                                    'subtotal8',
                                    'amount0',
                                    [
                                        TaxAmountBuilder::init(
                                            'tax_rate_description4',
                                            'amount8'
                                        )
                                            ->taxRatePercentage('tax_rate_percentage0')
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    ],
                                    'item_id8'
                                )
                                    ->quantity(70.14)
                                    ->discounts(
                                        [
                                            null,
                                            CreditNoteLineItemDiscountBuilder::init(
                                                '',
                                                '',
                                                0.0,
                                                '',
                                                []
                                            )->build()
                                        ]
                                    )
                                    ->startTimeInclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->endTimeExclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ]
                        )
                            ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->memo('memo2')
                            ->reason(Reason::ENUM_ORDER_CHANGE)
                            ->creditNotePdf('credit_note_pdf4')
                            ->minimumAmountRefunded('minimum_amount_refunded0')
                            ->discounts(
                                [
                                    CreditNoteDiscountBuilder::init(
                                        0.0,
                                        ''
                                    )->build(),
                                    CreditNoteDiscountBuilder::init(
                                        0.0,
                                        ''
                                    )->build(),
                                    CreditNoteDiscountBuilder::init(
                                        0.0,
                                        ''
                                    )->build()
                                ]
                            )
                            ->maximumAmountAdjustment(
                                CreditNoteDiscountBuilder::init(
                                    144.34,
                                    'amount_applied8'
                                )
                                    ->reason('reason2')
                                    ->appliesToPrices(
                                        [
                                            CreditNoteDiscountAppliesToPriceBuilder::init(
                                                'id6',
                                                'name6'
                                            )
                                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                                ->build()
                                        ]
                                    )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build(),
                        CreditNoteBuilder::init(
                            'id8',
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                            'credit_note_number8',
                            'invoice_id8',
                            Type3::REFUND,
                            'subtotal8',
                            'total2',
                            CustomerMinifiedBuilder::init(
                                'id0'
                            )
                                ->externalCustomerId('external_customer_id6')
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            [
                                CreditNoteLineItemBuilder::init(
                                    'id8',
                                    'name8',
                                    'subtotal8',
                                    'amount0',
                                    [
                                        TaxAmountBuilder::init(
                                            'tax_rate_description4',
                                            'amount8'
                                        )
                                            ->taxRatePercentage('tax_rate_percentage0')
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    ],
                                    'item_id8'
                                )
                                    ->quantity(70.14)
                                    ->discounts(
                                        [
                                            null,
                                            CreditNoteLineItemDiscountBuilder::init(
                                                '',
                                                '',
                                                0.0,
                                                '',
                                                []
                                            )->build()
                                        ]
                                    )
                                    ->startTimeInclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->endTimeExclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                CreditNoteLineItemBuilder::init(
                                    'id8',
                                    'name8',
                                    'subtotal8',
                                    'amount0',
                                    [
                                        TaxAmountBuilder::init(
                                            'tax_rate_description4',
                                            'amount8'
                                        )
                                            ->taxRatePercentage('tax_rate_percentage0')
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    ],
                                    'item_id8'
                                )
                                    ->quantity(70.14)
                                    ->discounts(
                                        [
                                            null,
                                            CreditNoteLineItemDiscountBuilder::init(
                                                '',
                                                '',
                                                0.0,
                                                '',
                                                []
                                            )->build()
                                        ]
                                    )
                                    ->startTimeInclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->endTimeExclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                CreditNoteLineItemBuilder::init(
                                    'id8',
                                    'name8',
                                    'subtotal8',
                                    'amount0',
                                    [
                                        TaxAmountBuilder::init(
                                            'tax_rate_description4',
                                            'amount8'
                                        )
                                            ->taxRatePercentage('tax_rate_percentage0')
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    ],
                                    'item_id8'
                                )
                                    ->quantity(70.14)
                                    ->discounts(
                                        [
                                            null,
                                            CreditNoteLineItemDiscountBuilder::init(
                                                '',
                                                '',
                                                0.0,
                                                '',
                                                []
                                            )->build()
                                        ]
                                    )
                                    ->startTimeInclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->endTimeExclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ]
                        )
                            ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->memo('memo2')
                            ->reason(Reason::ENUM_ORDER_CHANGE)
                            ->creditNotePdf('credit_note_pdf4')
                            ->minimumAmountRefunded('minimum_amount_refunded0')
                            ->discounts(
                                [
                                    CreditNoteDiscountBuilder::init(
                                        0.0,
                                        ''
                                    )->build(),
                                    CreditNoteDiscountBuilder::init(
                                        0.0,
                                        ''
                                    )->build(),
                                    CreditNoteDiscountBuilder::init(
                                        0.0,
                                        ''
                                    )->build()
                                ]
                            )
                            ->maximumAmountAdjustment(
                                CreditNoteDiscountBuilder::init(
                                    144.34,
                                    'amount_applied8'
                                )
                                    ->reason('reason2')
                                    ->appliesToPrices(
                                        [
                                            CreditNoteDiscountAppliesToPriceBuilder::init(
                                                'id6',
                                                'name6'
                                            )
                                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                                ->build()
                                        ]
                                    )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build(),
                        CreditNoteBuilder::init(
                            'id8',
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                            'credit_note_number8',
                            'invoice_id8',
                            Type3::REFUND,
                            'subtotal8',
                            'total2',
                            CustomerMinifiedBuilder::init(
                                'id0'
                            )
                                ->externalCustomerId('external_customer_id6')
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            [
                                CreditNoteLineItemBuilder::init(
                                    'id8',
                                    'name8',
                                    'subtotal8',
                                    'amount0',
                                    [
                                        TaxAmountBuilder::init(
                                            'tax_rate_description4',
                                            'amount8'
                                        )
                                            ->taxRatePercentage('tax_rate_percentage0')
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    ],
                                    'item_id8'
                                )
                                    ->quantity(70.14)
                                    ->discounts(
                                        [
                                            null,
                                            CreditNoteLineItemDiscountBuilder::init(
                                                '',
                                                '',
                                                0.0,
                                                '',
                                                []
                                            )->build()
                                        ]
                                    )
                                    ->startTimeInclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->endTimeExclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                CreditNoteLineItemBuilder::init(
                                    'id8',
                                    'name8',
                                    'subtotal8',
                                    'amount0',
                                    [
                                        TaxAmountBuilder::init(
                                            'tax_rate_description4',
                                            'amount8'
                                        )
                                            ->taxRatePercentage('tax_rate_percentage0')
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    ],
                                    'item_id8'
                                )
                                    ->quantity(70.14)
                                    ->discounts(
                                        [
                                            null,
                                            CreditNoteLineItemDiscountBuilder::init(
                                                '',
                                                '',
                                                0.0,
                                                '',
                                                []
                                            )->build()
                                        ]
                                    )
                                    ->startTimeInclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->endTimeExclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                CreditNoteLineItemBuilder::init(
                                    'id8',
                                    'name8',
                                    'subtotal8',
                                    'amount0',
                                    [
                                        TaxAmountBuilder::init(
                                            'tax_rate_description4',
                                            'amount8'
                                        )
                                            ->taxRatePercentage('tax_rate_percentage0')
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    ],
                                    'item_id8'
                                )
                                    ->quantity(70.14)
                                    ->discounts(
                                        [
                                            null,
                                            CreditNoteLineItemDiscountBuilder::init(
                                                '',
                                                '',
                                                0.0,
                                                '',
                                                []
                                            )->build()
                                        ]
                                    )
                                    ->startTimeInclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->endTimeExclusive(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ]
                        )
                            ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->memo('memo2')
                            ->reason(Reason::ENUM_ORDER_CHANGE)
                            ->creditNotePdf('credit_note_pdf4')
                            ->minimumAmountRefunded('minimum_amount_refunded0')
                            ->discounts(
                                [
                                    CreditNoteDiscountBuilder::init(
                                        0.0,
                                        ''
                                    )->build(),
                                    CreditNoteDiscountBuilder::init(
                                        0.0,
                                        ''
                                    )->build(),
                                    CreditNoteDiscountBuilder::init(
                                        0.0,
                                        ''
                                    )->build()
                                ]
                            )
                            ->maximumAmountAdjustment(
                                CreditNoteDiscountBuilder::init(
                                    144.34,
                                    'amount_applied8'
                                )
                                    ->reason('reason2')
                                    ->appliesToPrices(
                                        [
                                            CreditNoteDiscountAppliesToPriceBuilder::init(
                                                'id6',
                                                'name6'
                                            )
                                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                                ->build()
                                        ]
                                    )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build()
                    ],
                    [
                        CreatedInvoiceBuilder::init(
                            [
                                'key0' => 'metadata1',
                                'key1' => 'metadata2'
                            ],
                            AutoCollectionBuilder::init()
                                ->nextAttemptAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                ->previouslyAttemptedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                ->enabled(false)
                                ->numAttempts(160)
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            'amount_due4',
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                            'currency2',
                            CustomerMinifiedBuilder::init(
                                'id0'
                            )
                                ->externalCustomerId('external_customer_id6')
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            'id2',
                            'invoice_number6',
                            'total8',
                            [
                                CustomerBalanceTransactionBuilder::init(
                                    'id4',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'starting_balance6',
                                    'ending_balance6',
                                    'amount6',
                                    Action::EXTERNAL_PAYMENT,
                                    Type4::INCREMENT
                                )
                                    ->description('description4')
                                    ->invoice(
                                        InvoiceTinyBuilder::init(
                                            'id6'
                                        )
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    )
                                    ->creditNote(
                                        CreditNoteTinyBuilder::init(
                                            'id0'
                                        )
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            Status1::PAID,
                            InvoiceSource::SUBSCRIPTION,
                            false,
                            [
                                CreditNoteSummaryBuilder::init(
                                    'id2',
                                    'credit_note_number4',
                                    'reason2',
                                    'total8',
                                    'type8'
                                )
                                    ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->memo('memo6')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                CreditNoteSummaryBuilder::init(
                                    'id2',
                                    'credit_note_number4',
                                    'reason2',
                                    'total8',
                                    'type8'
                                )
                                    ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->memo('memo6')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            [
                                PaymentAttemptBuilder::init(
                                    'id4',
                                    'amount6',
                                    false,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                                )
                                    ->paymentProvider(PaymentProvider::STRIPE)
                                    ->paymentProviderId('payment_provider_id6')
                                    ->receiptPdf('receipt_pdf0')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                PaymentAttemptBuilder::init(
                                    'id4',
                                    'amount6',
                                    false,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                                )
                                    ->paymentProvider(PaymentProvider::STRIPE)
                                    ->paymentProviderId('payment_provider_id6')
                                    ->receiptPdf('receipt_pdf0')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                PaymentAttemptBuilder::init(
                                    'id4',
                                    'amount6',
                                    false,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                                )
                                    ->paymentProvider(PaymentProvider::STRIPE)
                                    ->paymentProviderId('payment_provider_id6')
                                    ->receiptPdf('receipt_pdf0')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            [
                                PercentageDiscountBuilder::init(
                                    1
                                )
                                    ->appliesToPriceIds(
                                        [
                                            'applies_to_price_ids0',
                                            'applies_to_price_ids1'
                                        ]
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
                                    ->reason('reason8')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            [
                                InvoiceLineItemBuilder::init(
                                    'amount0',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
                                    'name8',
                                    70.14,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'subtotal8',
                                    'adjusted_subtotal4',
                                    'credits_applied0',
                                    'partially_invoiced_amount6',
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
                                    'id8',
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
                                )
                                    ->grouping('grouping0')
                                    ->usageCustomerIds(
                                        [
                                            'usage_customer_ids6',
                                            'usage_customer_ids5',
                                            'usage_customer_ids4'
                                        ]
                                    )
                                    ->filter('filter4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                InvoiceLineItemBuilder::init(
                                    'amount0',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
                                    'name8',
                                    70.14,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'subtotal8',
                                    'adjusted_subtotal4',
                                    'credits_applied0',
                                    'partially_invoiced_amount6',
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
                                    'id8',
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
                                )
                                    ->grouping('grouping0')
                                    ->usageCustomerIds(
                                        [
                                            'usage_customer_ids6',
                                            'usage_customer_ids5',
                                            'usage_customer_ids4'
                                        ]
                                    )
                                    ->filter('filter4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            'subtotal4',
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                            false
                        )
                            ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->paidAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->issuedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->scheduledIssueAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->issueFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->syncFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->paymentFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->paymentStartedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->dueDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->invoicePdf('invoice_pdf2')
                            ->subscription(
                                SubscriptionMinifiedBuilder::init(
                                    'id4'
                                )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->shippingAddress(
                                AddressBuilder::init()
                                    ->line1('line12')
                                    ->line2('line24')
                                    ->city('city0')
                                    ->state('state6')
                                    ->postalCode('postal_code2')
                                    ->country('country4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->billingAddress(
                                AddressBuilder::init()
                                    ->line1('line10')
                                    ->line2('line22')
                                    ->city('city2')
                                    ->state('state6')
                                    ->postalCode('postal_code0')
                                    ->country('country2')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->hostedInvoiceUrl('hosted_invoice_url6')
                            ->eligibleToIssueAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->customerTaxId(
                                CustomerTaxIdBuilder::init(
                                    Country::HK,
                                    Type5::CH_UID,
                                    'value2'
                                )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->memo('memo6')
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
                            ->minimumAmount('minimum_amount0')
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
                            ->maximumAmount('maximum_amount2')
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build(),
                        CreatedInvoiceBuilder::init(
                            [
                                'key0' => 'metadata1',
                                'key1' => 'metadata2'
                            ],
                            AutoCollectionBuilder::init()
                                ->nextAttemptAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                ->previouslyAttemptedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                ->enabled(false)
                                ->numAttempts(160)
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            'amount_due4',
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                            'currency2',
                            CustomerMinifiedBuilder::init(
                                'id0'
                            )
                                ->externalCustomerId('external_customer_id6')
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            'id2',
                            'invoice_number6',
                            'total8',
                            [
                                CustomerBalanceTransactionBuilder::init(
                                    'id4',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'starting_balance6',
                                    'ending_balance6',
                                    'amount6',
                                    Action::EXTERNAL_PAYMENT,
                                    Type4::INCREMENT
                                )
                                    ->description('description4')
                                    ->invoice(
                                        InvoiceTinyBuilder::init(
                                            'id6'
                                        )
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    )
                                    ->creditNote(
                                        CreditNoteTinyBuilder::init(
                                            'id0'
                                        )
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            Status1::PAID,
                            InvoiceSource::SUBSCRIPTION,
                            false,
                            [
                                CreditNoteSummaryBuilder::init(
                                    'id2',
                                    'credit_note_number4',
                                    'reason2',
                                    'total8',
                                    'type8'
                                )
                                    ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->memo('memo6')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                CreditNoteSummaryBuilder::init(
                                    'id2',
                                    'credit_note_number4',
                                    'reason2',
                                    'total8',
                                    'type8'
                                )
                                    ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->memo('memo6')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            [
                                PaymentAttemptBuilder::init(
                                    'id4',
                                    'amount6',
                                    false,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                                )
                                    ->paymentProvider(PaymentProvider::STRIPE)
                                    ->paymentProviderId('payment_provider_id6')
                                    ->receiptPdf('receipt_pdf0')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                PaymentAttemptBuilder::init(
                                    'id4',
                                    'amount6',
                                    false,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                                )
                                    ->paymentProvider(PaymentProvider::STRIPE)
                                    ->paymentProviderId('payment_provider_id6')
                                    ->receiptPdf('receipt_pdf0')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                PaymentAttemptBuilder::init(
                                    'id4',
                                    'amount6',
                                    false,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                                )
                                    ->paymentProvider(PaymentProvider::STRIPE)
                                    ->paymentProviderId('payment_provider_id6')
                                    ->receiptPdf('receipt_pdf0')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            [
                                PercentageDiscountBuilder::init(
                                    1
                                )
                                    ->appliesToPriceIds(
                                        [
                                            'applies_to_price_ids0',
                                            'applies_to_price_ids1'
                                        ]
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
                                    ->reason('reason8')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            [
                                InvoiceLineItemBuilder::init(
                                    'amount0',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
                                    'name8',
                                    70.14,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'subtotal8',
                                    'adjusted_subtotal4',
                                    'credits_applied0',
                                    'partially_invoiced_amount6',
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
                                    'id8',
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
                                )
                                    ->grouping('grouping0')
                                    ->usageCustomerIds(
                                        [
                                            'usage_customer_ids6',
                                            'usage_customer_ids5',
                                            'usage_customer_ids4'
                                        ]
                                    )
                                    ->filter('filter4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                InvoiceLineItemBuilder::init(
                                    'amount0',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
                                    'name8',
                                    70.14,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'subtotal8',
                                    'adjusted_subtotal4',
                                    'credits_applied0',
                                    'partially_invoiced_amount6',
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
                                    'id8',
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
                                )
                                    ->grouping('grouping0')
                                    ->usageCustomerIds(
                                        [
                                            'usage_customer_ids6',
                                            'usage_customer_ids5',
                                            'usage_customer_ids4'
                                        ]
                                    )
                                    ->filter('filter4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            'subtotal4',
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                            false
                        )
                            ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->paidAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->issuedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->scheduledIssueAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->issueFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->syncFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->paymentFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->paymentStartedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->dueDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->invoicePdf('invoice_pdf2')
                            ->subscription(
                                SubscriptionMinifiedBuilder::init(
                                    'id4'
                                )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->shippingAddress(
                                AddressBuilder::init()
                                    ->line1('line12')
                                    ->line2('line24')
                                    ->city('city0')
                                    ->state('state6')
                                    ->postalCode('postal_code2')
                                    ->country('country4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->billingAddress(
                                AddressBuilder::init()
                                    ->line1('line10')
                                    ->line2('line22')
                                    ->city('city2')
                                    ->state('state6')
                                    ->postalCode('postal_code0')
                                    ->country('country2')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->hostedInvoiceUrl('hosted_invoice_url6')
                            ->eligibleToIssueAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->customerTaxId(
                                CustomerTaxIdBuilder::init(
                                    Country::HK,
                                    Type5::CH_UID,
                                    'value2'
                                )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->memo('memo6')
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
                            ->minimumAmount('minimum_amount0')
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
                            ->maximumAmount('maximum_amount2')
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build(),
                        CreatedInvoiceBuilder::init(
                            [
                                'key0' => 'metadata1',
                                'key1' => 'metadata2'
                            ],
                            AutoCollectionBuilder::init()
                                ->nextAttemptAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                ->previouslyAttemptedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                ->enabled(false)
                                ->numAttempts(160)
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            'amount_due4',
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                            'currency2',
                            CustomerMinifiedBuilder::init(
                                'id0'
                            )
                                ->externalCustomerId('external_customer_id6')
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            'id2',
                            'invoice_number6',
                            'total8',
                            [
                                CustomerBalanceTransactionBuilder::init(
                                    'id4',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'starting_balance6',
                                    'ending_balance6',
                                    'amount6',
                                    Action::EXTERNAL_PAYMENT,
                                    Type4::INCREMENT
                                )
                                    ->description('description4')
                                    ->invoice(
                                        InvoiceTinyBuilder::init(
                                            'id6'
                                        )
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    )
                                    ->creditNote(
                                        CreditNoteTinyBuilder::init(
                                            'id0'
                                        )
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            Status1::PAID,
                            InvoiceSource::SUBSCRIPTION,
                            false,
                            [
                                CreditNoteSummaryBuilder::init(
                                    'id2',
                                    'credit_note_number4',
                                    'reason2',
                                    'total8',
                                    'type8'
                                )
                                    ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->memo('memo6')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                CreditNoteSummaryBuilder::init(
                                    'id2',
                                    'credit_note_number4',
                                    'reason2',
                                    'total8',
                                    'type8'
                                )
                                    ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->memo('memo6')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            [
                                PaymentAttemptBuilder::init(
                                    'id4',
                                    'amount6',
                                    false,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                                )
                                    ->paymentProvider(PaymentProvider::STRIPE)
                                    ->paymentProviderId('payment_provider_id6')
                                    ->receiptPdf('receipt_pdf0')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                PaymentAttemptBuilder::init(
                                    'id4',
                                    'amount6',
                                    false,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                                )
                                    ->paymentProvider(PaymentProvider::STRIPE)
                                    ->paymentProviderId('payment_provider_id6')
                                    ->receiptPdf('receipt_pdf0')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                PaymentAttemptBuilder::init(
                                    'id4',
                                    'amount6',
                                    false,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                                )
                                    ->paymentProvider(PaymentProvider::STRIPE)
                                    ->paymentProviderId('payment_provider_id6')
                                    ->receiptPdf('receipt_pdf0')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            [
                                PercentageDiscountBuilder::init(
                                    1
                                )
                                    ->appliesToPriceIds(
                                        [
                                            'applies_to_price_ids0',
                                            'applies_to_price_ids1'
                                        ]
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
                                    ->reason('reason8')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            [
                                InvoiceLineItemBuilder::init(
                                    'amount0',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
                                    'name8',
                                    70.14,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'subtotal8',
                                    'adjusted_subtotal4',
                                    'credits_applied0',
                                    'partially_invoiced_amount6',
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
                                    'id8',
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
                                )
                                    ->grouping('grouping0')
                                    ->usageCustomerIds(
                                        [
                                            'usage_customer_ids6',
                                            'usage_customer_ids5',
                                            'usage_customer_ids4'
                                        ]
                                    )
                                    ->filter('filter4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                InvoiceLineItemBuilder::init(
                                    'amount0',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
                                    'name8',
                                    70.14,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'subtotal8',
                                    'adjusted_subtotal4',
                                    'credits_applied0',
                                    'partially_invoiced_amount6',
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
                                    'id8',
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
                                )
                                    ->grouping('grouping0')
                                    ->usageCustomerIds(
                                        [
                                            'usage_customer_ids6',
                                            'usage_customer_ids5',
                                            'usage_customer_ids4'
                                        ]
                                    )
                                    ->filter('filter4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            'subtotal4',
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                            false
                        )
                            ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->paidAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->issuedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->scheduledIssueAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->issueFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->syncFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->paymentFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->paymentStartedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->dueDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->invoicePdf('invoice_pdf2')
                            ->subscription(
                                SubscriptionMinifiedBuilder::init(
                                    'id4'
                                )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->shippingAddress(
                                AddressBuilder::init()
                                    ->line1('line12')
                                    ->line2('line24')
                                    ->city('city0')
                                    ->state('state6')
                                    ->postalCode('postal_code2')
                                    ->country('country4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->billingAddress(
                                AddressBuilder::init()
                                    ->line1('line10')
                                    ->line2('line22')
                                    ->city('city2')
                                    ->state('state6')
                                    ->postalCode('postal_code0')
                                    ->country('country2')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->hostedInvoiceUrl('hosted_invoice_url6')
                            ->eligibleToIssueAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->customerTaxId(
                                CustomerTaxIdBuilder::init(
                                    Country::HK,
                                    Type5::CH_UID,
                                    'value2'
                                )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->memo('memo6')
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
                            ->minimumAmount('minimum_amount0')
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
                            ->maximumAmount('maximum_amount2')
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build()
                    ],
                    [
                        InvoiceBuilder::init(
                            [
                                'key0' => 'metadata5',
                                'key1' => 'metadata6',
                                'key2' => 'metadata7'
                            ],
                            AutoCollectionBuilder::init()
                                ->nextAttemptAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                ->previouslyAttemptedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                ->enabled(false)
                                ->numAttempts(160)
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            'amount_due0',
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                            'currency8',
                            CustomerMinifiedBuilder::init(
                                'id0'
                            )
                                ->externalCustomerId('external_customer_id6')
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            'id8',
                            'invoice_number2',
                            'total2',
                            [
                                CustomerBalanceTransactionBuilder::init(
                                    'id4',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'starting_balance6',
                                    'ending_balance6',
                                    'amount6',
                                    Action::EXTERNAL_PAYMENT,
                                    Type4::INCREMENT
                                )
                                    ->description('description4')
                                    ->invoice(
                                        InvoiceTinyBuilder::init(
                                            'id6'
                                        )
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    )
                                    ->creditNote(
                                        CreditNoteTinyBuilder::init(
                                            'id0'
                                        )
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                CustomerBalanceTransactionBuilder::init(
                                    'id4',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'starting_balance6',
                                    'ending_balance6',
                                    'amount6',
                                    Action::EXTERNAL_PAYMENT,
                                    Type4::INCREMENT
                                )
                                    ->description('description4')
                                    ->invoice(
                                        InvoiceTinyBuilder::init(
                                            'id6'
                                        )
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    )
                                    ->creditNote(
                                        CreditNoteTinyBuilder::init(
                                            'id0'
                                        )
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            Status1::ISSUED,
                            InvoiceSource::ONE_OFF,
                            false,
                            [
                                CreditNoteSummaryBuilder::init(
                                    'id2',
                                    'credit_note_number4',
                                    'reason2',
                                    'total8',
                                    'type8'
                                )
                                    ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->memo('memo6')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            [
                                PaymentAttemptBuilder::init(
                                    'id4',
                                    'amount6',
                                    false,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                                )
                                    ->paymentProvider(PaymentProvider::STRIPE)
                                    ->paymentProviderId('payment_provider_id6')
                                    ->receiptPdf('receipt_pdf0')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                PaymentAttemptBuilder::init(
                                    'id4',
                                    'amount6',
                                    false,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                                )
                                    ->paymentProvider(PaymentProvider::STRIPE)
                                    ->paymentProviderId('payment_provider_id6')
                                    ->receiptPdf('receipt_pdf0')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            [
                                PercentageDiscountBuilder::init(
                                    1
                                )
                                    ->appliesToPriceIds(
                                        [
                                            'applies_to_price_ids0',
                                            'applies_to_price_ids1'
                                        ]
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
                                    ->reason('reason8')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                PercentageDiscountBuilder::init(
                                    1
                                )
                                    ->appliesToPriceIds(
                                        [
                                            'applies_to_price_ids0',
                                            'applies_to_price_ids1'
                                        ]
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
                                    ->reason('reason8')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                PercentageDiscountBuilder::init(
                                    1
                                )
                                    ->appliesToPriceIds(
                                        [
                                            'applies_to_price_ids0',
                                            'applies_to_price_ids1'
                                        ]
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
                                    ->reason('reason8')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            [
                                InvoiceLineItemBuilder::init(
                                    'amount0',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
                                    'name8',
                                    70.14,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'subtotal8',
                                    'adjusted_subtotal4',
                                    'credits_applied0',
                                    'partially_invoiced_amount6',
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
                                    'id8',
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
                                )
                                    ->grouping('grouping0')
                                    ->usageCustomerIds(
                                        [
                                            'usage_customer_ids6',
                                            'usage_customer_ids5',
                                            'usage_customer_ids4'
                                        ]
                                    )
                                    ->filter('filter4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                InvoiceLineItemBuilder::init(
                                    'amount0',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
                                    'name8',
                                    70.14,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'subtotal8',
                                    'adjusted_subtotal4',
                                    'credits_applied0',
                                    'partially_invoiced_amount6',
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
                                    'id8',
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
                                )
                                    ->grouping('grouping0')
                                    ->usageCustomerIds(
                                        [
                                            'usage_customer_ids6',
                                            'usage_customer_ids5',
                                            'usage_customer_ids4'
                                        ]
                                    )
                                    ->filter('filter4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                InvoiceLineItemBuilder::init(
                                    'amount0',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
                                    'name8',
                                    70.14,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'subtotal8',
                                    'adjusted_subtotal4',
                                    'credits_applied0',
                                    'partially_invoiced_amount6',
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
                                    'id8',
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
                                )
                                    ->grouping('grouping0')
                                    ->usageCustomerIds(
                                        [
                                            'usage_customer_ids6',
                                            'usage_customer_ids5',
                                            'usage_customer_ids4'
                                        ]
                                    )
                                    ->filter('filter4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            'subtotal8',
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                        )
                            ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->paidAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->issuedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->scheduledIssueAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->issueFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->syncFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->paymentFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->paymentStartedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->dueDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->invoicePdf('invoice_pdf6')
                            ->subscription(
                                SubscriptionMinifiedBuilder::init(
                                    'id4'
                                )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->shippingAddress(
                                AddressBuilder::init()
                                    ->line1('line12')
                                    ->line2('line24')
                                    ->city('city0')
                                    ->state('state6')
                                    ->postalCode('postal_code2')
                                    ->country('country4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->billingAddress(
                                AddressBuilder::init()
                                    ->line1('line10')
                                    ->line2('line22')
                                    ->city('city2')
                                    ->state('state6')
                                    ->postalCode('postal_code0')
                                    ->country('country2')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->hostedInvoiceUrl('hosted_invoice_url0')
                            ->eligibleToIssueAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->customerTaxId(
                                CustomerTaxIdBuilder::init(
                                    Country::HK,
                                    Type5::CH_UID,
                                    'value2'
                                )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->memo('memo2')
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
                            ->minimumAmount('minimum_amount4')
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
                            ->build(),
                        InvoiceBuilder::init(
                            [
                                'key0' => 'metadata5',
                                'key1' => 'metadata6',
                                'key2' => 'metadata7'
                            ],
                            AutoCollectionBuilder::init()
                                ->nextAttemptAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                ->previouslyAttemptedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                ->enabled(false)
                                ->numAttempts(160)
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            'amount_due0',
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                            'currency8',
                            CustomerMinifiedBuilder::init(
                                'id0'
                            )
                                ->externalCustomerId('external_customer_id6')
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            'id8',
                            'invoice_number2',
                            'total2',
                            [
                                CustomerBalanceTransactionBuilder::init(
                                    'id4',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'starting_balance6',
                                    'ending_balance6',
                                    'amount6',
                                    Action::EXTERNAL_PAYMENT,
                                    Type4::INCREMENT
                                )
                                    ->description('description4')
                                    ->invoice(
                                        InvoiceTinyBuilder::init(
                                            'id6'
                                        )
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    )
                                    ->creditNote(
                                        CreditNoteTinyBuilder::init(
                                            'id0'
                                        )
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                CustomerBalanceTransactionBuilder::init(
                                    'id4',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'starting_balance6',
                                    'ending_balance6',
                                    'amount6',
                                    Action::EXTERNAL_PAYMENT,
                                    Type4::INCREMENT
                                )
                                    ->description('description4')
                                    ->invoice(
                                        InvoiceTinyBuilder::init(
                                            'id6'
                                        )
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    )
                                    ->creditNote(
                                        CreditNoteTinyBuilder::init(
                                            'id0'
                                        )
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            Status1::ISSUED,
                            InvoiceSource::ONE_OFF,
                            false,
                            [
                                CreditNoteSummaryBuilder::init(
                                    'id2',
                                    'credit_note_number4',
                                    'reason2',
                                    'total8',
                                    'type8'
                                )
                                    ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->memo('memo6')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            [
                                PaymentAttemptBuilder::init(
                                    'id4',
                                    'amount6',
                                    false,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                                )
                                    ->paymentProvider(PaymentProvider::STRIPE)
                                    ->paymentProviderId('payment_provider_id6')
                                    ->receiptPdf('receipt_pdf0')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                PaymentAttemptBuilder::init(
                                    'id4',
                                    'amount6',
                                    false,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                                )
                                    ->paymentProvider(PaymentProvider::STRIPE)
                                    ->paymentProviderId('payment_provider_id6')
                                    ->receiptPdf('receipt_pdf0')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            [
                                PercentageDiscountBuilder::init(
                                    1
                                )
                                    ->appliesToPriceIds(
                                        [
                                            'applies_to_price_ids0',
                                            'applies_to_price_ids1'
                                        ]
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
                                    ->reason('reason8')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                PercentageDiscountBuilder::init(
                                    1
                                )
                                    ->appliesToPriceIds(
                                        [
                                            'applies_to_price_ids0',
                                            'applies_to_price_ids1'
                                        ]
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
                                    ->reason('reason8')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                PercentageDiscountBuilder::init(
                                    1
                                )
                                    ->appliesToPriceIds(
                                        [
                                            'applies_to_price_ids0',
                                            'applies_to_price_ids1'
                                        ]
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
                                    ->reason('reason8')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            [
                                InvoiceLineItemBuilder::init(
                                    'amount0',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
                                    'name8',
                                    70.14,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'subtotal8',
                                    'adjusted_subtotal4',
                                    'credits_applied0',
                                    'partially_invoiced_amount6',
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
                                    'id8',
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
                                )
                                    ->grouping('grouping0')
                                    ->usageCustomerIds(
                                        [
                                            'usage_customer_ids6',
                                            'usage_customer_ids5',
                                            'usage_customer_ids4'
                                        ]
                                    )
                                    ->filter('filter4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                InvoiceLineItemBuilder::init(
                                    'amount0',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
                                    'name8',
                                    70.14,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'subtotal8',
                                    'adjusted_subtotal4',
                                    'credits_applied0',
                                    'partially_invoiced_amount6',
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
                                    'id8',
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
                                )
                                    ->grouping('grouping0')
                                    ->usageCustomerIds(
                                        [
                                            'usage_customer_ids6',
                                            'usage_customer_ids5',
                                            'usage_customer_ids4'
                                        ]
                                    )
                                    ->filter('filter4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                InvoiceLineItemBuilder::init(
                                    'amount0',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
                                    'name8',
                                    70.14,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'subtotal8',
                                    'adjusted_subtotal4',
                                    'credits_applied0',
                                    'partially_invoiced_amount6',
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
                                    'id8',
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
                                )
                                    ->grouping('grouping0')
                                    ->usageCustomerIds(
                                        [
                                            'usage_customer_ids6',
                                            'usage_customer_ids5',
                                            'usage_customer_ids4'
                                        ]
                                    )
                                    ->filter('filter4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            'subtotal8',
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                        )
                            ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->paidAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->issuedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->scheduledIssueAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->issueFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->syncFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->paymentFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->paymentStartedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->dueDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->invoicePdf('invoice_pdf6')
                            ->subscription(
                                SubscriptionMinifiedBuilder::init(
                                    'id4'
                                )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->shippingAddress(
                                AddressBuilder::init()
                                    ->line1('line12')
                                    ->line2('line24')
                                    ->city('city0')
                                    ->state('state6')
                                    ->postalCode('postal_code2')
                                    ->country('country4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->billingAddress(
                                AddressBuilder::init()
                                    ->line1('line10')
                                    ->line2('line22')
                                    ->city('city2')
                                    ->state('state6')
                                    ->postalCode('postal_code0')
                                    ->country('country2')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->hostedInvoiceUrl('hosted_invoice_url0')
                            ->eligibleToIssueAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->customerTaxId(
                                CustomerTaxIdBuilder::init(
                                    Country::HK,
                                    Type5::CH_UID,
                                    'value2'
                                )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->memo('memo2')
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
                            ->minimumAmount('minimum_amount4')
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
                            ->build(),
                        InvoiceBuilder::init(
                            [
                                'key0' => 'metadata5',
                                'key1' => 'metadata6',
                                'key2' => 'metadata7'
                            ],
                            AutoCollectionBuilder::init()
                                ->nextAttemptAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                ->previouslyAttemptedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                ->enabled(false)
                                ->numAttempts(160)
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            'amount_due0',
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                            'currency8',
                            CustomerMinifiedBuilder::init(
                                'id0'
                            )
                                ->externalCustomerId('external_customer_id6')
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build(),
                            'id8',
                            'invoice_number2',
                            'total2',
                            [
                                CustomerBalanceTransactionBuilder::init(
                                    'id4',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'starting_balance6',
                                    'ending_balance6',
                                    'amount6',
                                    Action::EXTERNAL_PAYMENT,
                                    Type4::INCREMENT
                                )
                                    ->description('description4')
                                    ->invoice(
                                        InvoiceTinyBuilder::init(
                                            'id6'
                                        )
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    )
                                    ->creditNote(
                                        CreditNoteTinyBuilder::init(
                                            'id0'
                                        )
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                CustomerBalanceTransactionBuilder::init(
                                    'id4',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'starting_balance6',
                                    'ending_balance6',
                                    'amount6',
                                    Action::EXTERNAL_PAYMENT,
                                    Type4::INCREMENT
                                )
                                    ->description('description4')
                                    ->invoice(
                                        InvoiceTinyBuilder::init(
                                            'id6'
                                        )
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    )
                                    ->creditNote(
                                        CreditNoteTinyBuilder::init(
                                            'id0'
                                        )
                                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                            ->build()
                                    )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            Status1::ISSUED,
                            InvoiceSource::ONE_OFF,
                            false,
                            [
                                CreditNoteSummaryBuilder::init(
                                    'id2',
                                    'credit_note_number4',
                                    'reason2',
                                    'total8',
                                    'type8'
                                )
                                    ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                                    ->memo('memo6')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            [
                                PaymentAttemptBuilder::init(
                                    'id4',
                                    'amount6',
                                    false,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                                )
                                    ->paymentProvider(PaymentProvider::STRIPE)
                                    ->paymentProviderId('payment_provider_id6')
                                    ->receiptPdf('receipt_pdf0')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                PaymentAttemptBuilder::init(
                                    'id4',
                                    'amount6',
                                    false,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                                )
                                    ->paymentProvider(PaymentProvider::STRIPE)
                                    ->paymentProviderId('payment_provider_id6')
                                    ->receiptPdf('receipt_pdf0')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            [
                                PercentageDiscountBuilder::init(
                                    1
                                )
                                    ->appliesToPriceIds(
                                        [
                                            'applies_to_price_ids0',
                                            'applies_to_price_ids1'
                                        ]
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
                                    ->reason('reason8')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                PercentageDiscountBuilder::init(
                                    1
                                )
                                    ->appliesToPriceIds(
                                        [
                                            'applies_to_price_ids0',
                                            'applies_to_price_ids1'
                                        ]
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
                                    ->reason('reason8')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                PercentageDiscountBuilder::init(
                                    1
                                )
                                    ->appliesToPriceIds(
                                        [
                                            'applies_to_price_ids0',
                                            'applies_to_price_ids1'
                                        ]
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
                                    ->reason('reason8')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            [
                                InvoiceLineItemBuilder::init(
                                    'amount0',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
                                    'name8',
                                    70.14,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'subtotal8',
                                    'adjusted_subtotal4',
                                    'credits_applied0',
                                    'partially_invoiced_amount6',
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
                                    'id8',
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
                                )
                                    ->grouping('grouping0')
                                    ->usageCustomerIds(
                                        [
                                            'usage_customer_ids6',
                                            'usage_customer_ids5',
                                            'usage_customer_ids4'
                                        ]
                                    )
                                    ->filter('filter4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                InvoiceLineItemBuilder::init(
                                    'amount0',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
                                    'name8',
                                    70.14,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'subtotal8',
                                    'adjusted_subtotal4',
                                    'credits_applied0',
                                    'partially_invoiced_amount6',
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
                                    'id8',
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
                                )
                                    ->grouping('grouping0')
                                    ->usageCustomerIds(
                                        [
                                            'usage_customer_ids6',
                                            'usage_customer_ids5',
                                            'usage_customer_ids4'
                                        ]
                                    )
                                    ->filter('filter4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build(),
                                InvoiceLineItemBuilder::init(
                                    'amount0',
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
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
                                    'name8',
                                    70.14,
                                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                                    'subtotal8',
                                    'adjusted_subtotal4',
                                    'credits_applied0',
                                    'partially_invoiced_amount6',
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
                                    'id8',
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
                                )
                                    ->grouping('grouping0')
                                    ->usageCustomerIds(
                                        [
                                            'usage_customer_ids6',
                                            'usage_customer_ids5',
                                            'usage_customer_ids4'
                                        ]
                                    )
                                    ->filter('filter4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            ],
                            'subtotal8',
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                        )
                            ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->paidAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->issuedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->scheduledIssueAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->issueFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->syncFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->paymentFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->paymentStartedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->dueDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->invoicePdf('invoice_pdf6')
                            ->subscription(
                                SubscriptionMinifiedBuilder::init(
                                    'id4'
                                )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->shippingAddress(
                                AddressBuilder::init()
                                    ->line1('line12')
                                    ->line2('line24')
                                    ->city('city0')
                                    ->state('state6')
                                    ->postalCode('postal_code2')
                                    ->country('country4')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->billingAddress(
                                AddressBuilder::init()
                                    ->line1('line10')
                                    ->line2('line22')
                                    ->city('city2')
                                    ->state('state6')
                                    ->postalCode('postal_code0')
                                    ->country('country2')
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->hostedInvoiceUrl('hosted_invoice_url0')
                            ->eligibleToIssueAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                            ->customerTaxId(
                                CustomerTaxIdBuilder::init(
                                    Country::HK,
                                    Type5::CH_UID,
                                    'value2'
                                )
                                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                    ->build()
                            )
                            ->memo('memo2')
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
                            ->minimumAmount('minimum_amount4')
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
                            ->build()
                    ]
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->effectiveDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->changeOption('change_option4')
    ->planId('plan_id4')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

