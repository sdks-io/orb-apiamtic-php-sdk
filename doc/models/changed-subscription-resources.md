
# Changed Subscription Resources

*This model accepts additional fields of type array.*

## Structure

`ChangedSubscriptionResources`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `createdCreditNotes` | [`CreditNote[]`](../../doc/models/credit-note.md) | Required | The credit notes that were created as part of this operation. | getCreatedCreditNotes(): array | setCreatedCreditNotes(array createdCreditNotes): void |
| `voidedCreditNotes` | [`CreditNote[]`](../../doc/models/credit-note.md) | Required | The credit notes that were voided as part of this operation. | getVoidedCreditNotes(): array | setVoidedCreditNotes(array voidedCreditNotes): void |
| `createdInvoices` | [`CreatedInvoice[]`](../../doc/models/created-invoice.md) | Required | The invoices that were created as part of this operation. | getCreatedInvoices(): array | setCreatedInvoices(array createdInvoices): void |
| `voidedInvoices` | [`Invoice[]`](../../doc/models/invoice.md) | Required | The invoices that were voided as part of this operation. | getVoidedInvoices(): array | setVoidedInvoices(array voidedInvoices): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ChangedSubscriptionResourcesBuilder;
use ApiReferenceLib\Models\Builders\CreditNoteBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Type3;
use ApiReferenceLib\Models\Builders\CustomerMinifiedBuilder;
use ApiReferenceLib\ApiHelper;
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
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\Models\Builders\InvoiceLineItemBuilder;
use ApiReferenceLib\Models\Builders\MonetaryUsageDiscountAdjustmentBuilder;
use ApiReferenceLib\Models\Builders\MatrixSubLineItemBuilder;
use ApiReferenceLib\Models\Builders\SubLineItemMatrixConfigBuilder;
use ApiReferenceLib\Models\Builders\SubLineItemGroupingBuilder;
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
use ApiReferenceLib\Models\Builders\SubscriptionMinifiedBuilder;
use ApiReferenceLib\Models\Builders\AddressBuilder;
use ApiReferenceLib\Models\Builders\CustomerTaxIdBuilder;
use ApiReferenceLib\Models\Country;
use ApiReferenceLib\Models\Type5;
use ApiReferenceLib\Models\Builders\InvoiceBuilder;

$changedSubscriptionResources = ChangedSubscriptionResourcesBuilder::init(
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
                            CreditNoteLineItemDiscountBuilder::init(
                                '',
                                '',
                                0.0,
                                '',
                                []
                            )->build(),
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
            '8.00',
            DateTimeHelper::fromRfc3339DateTimeRequired('2022-05-01T07:01:31+00:00'),
            'USD',
            CustomerMinifiedBuilder::init(
                'id0'
            )
                ->externalCustomerId('external_customer_id6')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            'id2',
            'JYEFHK-00001',
            '8.00',
            [
                CustomerBalanceTransactionBuilder::init(
                    'cgZa3SXcsPTVyC4Y',
                    DateTimeHelper::fromRfc3339DateTimeRequired('2022-05-01T07:01:31+00:00'),
                    '33.00',
                    '22.00',
                    '11.00',
                    Action::EXTERNAL_PAYMENT,
                    Type4::INCREMENT
                )
                    ->description('An optional description')
                    ->invoice(
                        InvoiceTinyBuilder::init(
                            'gXcsPTVyC4YZa3Sc'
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
                    ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2022-05-01T07:01:31+00:00'))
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
                    ->receiptPdf('https://assets.withorb.com/receipt/rUHdhmg45vY45DX/qEAeuYePaphGMdFb')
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
            '8.00',
            DateTimeHelper::fromRfc3339DateTimeRequired('2022-05-01T07:00:00+00:00'),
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
            ->dueDate(DateTimeHelper::fromRfc3339DateTime('2022-05-30T07:00:00+00:00'))
            ->invoicePdf('https://assets.withorb.com/invoice/rUHdhmg45vY45DX/qEAeuYePaphGMdFb')
            ->subscription(
                SubscriptionMinifiedBuilder::init(
                    'VDGsT23osdLb84KD'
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
            '8.00',
            DateTimeHelper::fromRfc3339DateTimeRequired('2022-05-01T07:01:31+00:00'),
            'USD',
            CustomerMinifiedBuilder::init(
                'id0'
            )
                ->externalCustomerId('external_customer_id6')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            'id8',
            'JYEFHK-00001',
            '8.00',
            [
                CustomerBalanceTransactionBuilder::init(
                    'cgZa3SXcsPTVyC4Y',
                    DateTimeHelper::fromRfc3339DateTimeRequired('2022-05-01T07:01:31+00:00'),
                    '33.00',
                    '22.00',
                    '11.00',
                    Action::EXTERNAL_PAYMENT,
                    Type4::INCREMENT
                )
                    ->description('An optional description')
                    ->invoice(
                        InvoiceTinyBuilder::init(
                            'gXcsPTVyC4YZa3Sc'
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
                    ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2022-05-01T07:01:31+00:00'))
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
                    ->receiptPdf('https://assets.withorb.com/receipt/rUHdhmg45vY45DX/qEAeuYePaphGMdFb')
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
            '8.00',
            DateTimeHelper::fromRfc3339DateTimeRequired('2022-05-01T07:00:00+00:00')
        )
            ->voidedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
            ->paidAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
            ->issuedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
            ->scheduledIssueAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
            ->issueFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
            ->syncFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
            ->paymentFailedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
            ->paymentStartedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
            ->dueDate(DateTimeHelper::fromRfc3339DateTime('2022-05-30T07:00:00+00:00'))
            ->invoicePdf('https://assets.withorb.com/invoice/rUHdhmg45vY45DX/qEAeuYePaphGMdFb')
            ->subscription(
                SubscriptionMinifiedBuilder::init(
                    'VDGsT23osdLb84KD'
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
    ->build();
```

