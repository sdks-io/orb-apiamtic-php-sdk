
# Increment Ledger Entry

*This model accepts additional fields of type array.*

## Structure

`IncrementLedgerEntry`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `array<string,string>` | Required | User specified key-value pairs for the resource. If not present, this defaults to an empty dictionary. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): array | setMetadata(array metadata): void |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `ledgerSequenceNumber` | `int` | Required | - | getLedgerSequenceNumber(): int | setLedgerSequenceNumber(int ledgerSequenceNumber): void |
| `entryStatus` | [`string(EntryStatus)`](../../doc/models/entry-status.md) | Required | - | getEntryStatus(): string | setEntryStatus(string entryStatus): void |
| `customer` | [`CustomerMinified`](../../doc/models/customer-minified.md) | Required | - | getCustomer(): CustomerMinified | setCustomer(CustomerMinified customer): void |
| `startingBalance` | `float` | Required | - | getStartingBalance(): float | setStartingBalance(float startingBalance): void |
| `endingBalance` | `float` | Required | - | getEndingBalance(): float | setEndingBalance(float endingBalance): void |
| `amount` | `float` | Required | - | getAmount(): float | setAmount(float amount): void |
| `currency` | `string` | Required | - | getCurrency(): string | setCurrency(string currency): void |
| `createdAt` | `DateTime` | Required | - | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `description` | `?string` | Required | - | getDescription(): ?string | setDescription(?string description): void |
| `creditBlock` | [`AffectedBlock`](../../doc/models/affected-block.md) | Required | - | getCreditBlock(): AffectedBlock | setCreditBlock(AffectedBlock creditBlock): void |
| `entryType` | `string` | Required, Constant | **Value**: `'increment'` | getEntryType(): string | setEntryType(string entryType): void |
| `createdInvoices` | [`?(Invoice[])`](../../doc/models/invoice.md) | Optional | If the increment resulted in invoice creation, the list of created invoices | getCreatedInvoices(): ?array | setCreatedInvoices(?array createdInvoices): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\IncrementLedgerEntryBuilder;
use ApiReferenceLib\Models\EntryStatus;
use ApiReferenceLib\Models\Builders\CustomerMinifiedBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\AffectedBlockBuilder;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\Models\Builders\InvoiceBuilder;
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
use ApiReferenceLib\Models\Builders\SubscriptionMinifiedBuilder;
use ApiReferenceLib\Models\Builders\AddressBuilder;
use ApiReferenceLib\Models\Builders\CustomerTaxIdBuilder;
use ApiReferenceLib\Models\Country;
use ApiReferenceLib\Models\Type5;

$incrementLedgerEntry = IncrementLedgerEntryBuilder::init(
    [
        'key0' => 'metadata1',
        'key1' => 'metadata2'
    ],
    'id2',
    196,
    EntryStatus::COMMITTED,
    CustomerMinifiedBuilder::init(
        'id0'
    )
        ->externalCustomerId('external_customer_id6')
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    183.54,
    239.84,
    241.34,
    'currency2',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    AffectedBlockBuilder::init(
        'id0',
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
        ]
    )
        ->expiryDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
        ->perUnitCostBasis('per_unit_cost_basis0')
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build()
)
    ->description('description2')
    ->createdInvoices(
        [
            InvoiceBuilder::init(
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
            InvoiceBuilder::init(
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
            InvoiceBuilder::init(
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
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

