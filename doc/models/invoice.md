
# Invoice

An [`Invoice`](/core-concepts#invoice) is a fundamental billing entity, representing the request for payment for
a single subscription. This includes a set of line items, which correspond to prices in the subscription's plan and
can represent fixed recurring fees or usage-based fees. They are generated at the end of a billing period, or as
the result of an action, such as a cancellation.

*This model accepts additional fields of type array.*

## Structure

`Invoice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `array<string,string>` | Required | User specified key-value pairs for the resource. If not present, this defaults to an empty dictionary. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): array | setMetadata(array metadata): void |
| `voidedAt` | `?DateTime` | Required | If the invoice has a status of `void`, this gives a timestamp when the invoice was voided. | getVoidedAt(): ?\DateTime | setVoidedAt(?\DateTime voidedAt): void |
| `paidAt` | `?DateTime` | Required | If the invoice has a status of `paid`, this gives a timestamp when the invoice was paid. | getPaidAt(): ?\DateTime | setPaidAt(?\DateTime paidAt): void |
| `issuedAt` | `?DateTime` | Required | If the invoice has been issued, this will be the time it transitioned to `issued` (even if it is now in a different state.) | getIssuedAt(): ?\DateTime | setIssuedAt(?\DateTime issuedAt): void |
| `scheduledIssueAt` | `?DateTime` | Required | If the invoice is in draft, this timestamp will reflect when the invoice is scheduled to be issued. | getScheduledIssueAt(): ?\DateTime | setScheduledIssueAt(?\DateTime scheduledIssueAt): void |
| `autoCollection` | [`AutoCollection`](../../doc/models/auto-collection.md) | Required | - | getAutoCollection(): AutoCollection | setAutoCollection(AutoCollection autoCollection): void |
| `issueFailedAt` | `?DateTime` | Required | If the invoice failed to issue, this will be the last time it failed to issue (even if it is now in a different state.) | getIssueFailedAt(): ?\DateTime | setIssueFailedAt(?\DateTime issueFailedAt): void |
| `syncFailedAt` | `?DateTime` | Required | If the invoice failed to sync, this will be the last time an external invoicing provider sync was attempted. This field will always be `null` for invoices using Orb Invoicing. | getSyncFailedAt(): ?\DateTime | setSyncFailedAt(?\DateTime syncFailedAt): void |
| `paymentFailedAt` | `?DateTime` | Required | If payment was attempted on this invoice but failed, this will be the time of the most recent attempt. | getPaymentFailedAt(): ?\DateTime | setPaymentFailedAt(?\DateTime paymentFailedAt): void |
| `paymentStartedAt` | `?DateTime` | Required | If payment was attempted on this invoice, this will be the start time of the most recent attempt. This field is especially useful for delayed-notification payment mechanisms (like bank transfers), where payment can take 3 days or more. | getPaymentStartedAt(): ?\DateTime | setPaymentStartedAt(?\DateTime paymentStartedAt): void |
| `amountDue` | `string` | Required | This is the final amount required to be charged to the customer and reflects the application of the customer balance to the `total` of the invoice. | getAmountDue(): string | setAmountDue(string amountDue): void |
| `createdAt` | `DateTime` | Required | The creation time of the resource in Orb. | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `currency` | `string` | Required | An ISO 4217 currency string or `credits` | getCurrency(): string | setCurrency(string currency): void |
| `customer` | [`CustomerMinified`](../../doc/models/customer-minified.md) | Required | - | getCustomer(): CustomerMinified | setCustomer(CustomerMinified customer): void |
| `dueDate` | `?DateTime` | Required | When the invoice payment is due. The due date is null if the invoice is not yet finalized. | getDueDate(): ?\DateTime | setDueDate(?\DateTime dueDate): void |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `invoicePdf` | `?string` | Required | The link to download the PDF representation of the `Invoice`. | getInvoicePdf(): ?string | setInvoicePdf(?string invoicePdf): void |
| `invoiceNumber` | `string` | Required | Automatically generated invoice number to help track and reconcile invoices. Invoice numbers have a prefix such as `RFOBWG`. These can be sequential per account or customer. | getInvoiceNumber(): string | setInvoiceNumber(string invoiceNumber): void |
| `subscription` | [`?SubscriptionMinified`](../../doc/models/subscription-minified.md) | Required | - | getSubscription(): ?SubscriptionMinified | setSubscription(?SubscriptionMinified subscription): void |
| `total` | `string` | Required | The total after any minimums and discounts have been applied. | getTotal(): string | setTotal(string total): void |
| `customerBalanceTransactions` | [`CustomerBalanceTransaction[]`](../../doc/models/customer-balance-transaction.md) | Required | - | getCustomerBalanceTransactions(): array | setCustomerBalanceTransactions(array customerBalanceTransactions): void |
| `status` | [`string(Status1)`](../../doc/models/status-1.md) | Required | - | getStatus(): string | setStatus(string status): void |
| `invoiceSource` | [`string(InvoiceSource)`](../../doc/models/invoice-source.md) | Required | - | getInvoiceSource(): string | setInvoiceSource(string invoiceSource): void |
| `shippingAddress` | [`?Address`](../../doc/models/address.md) | Required | - | getShippingAddress(): ?Address | setShippingAddress(?Address shippingAddress): void |
| `billingAddress` | [`?Address`](../../doc/models/address.md) | Required | - | getBillingAddress(): ?Address | setBillingAddress(?Address billingAddress): void |
| `hostedInvoiceUrl` | `?string` | Required | A URL for the customer-facing invoice portal. This URL expires 60 days after the link is generated, or 30 days after the invoice's due date — whichever is later. | getHostedInvoiceUrl(): ?string | setHostedInvoiceUrl(?string hostedInvoiceUrl): void |
| `willAutoIssue` | `bool` | Required | This is true if the invoice will be automatically issued in the future, and false otherwise. | getWillAutoIssue(): bool | setWillAutoIssue(bool willAutoIssue): void |
| `eligibleToIssueAt` | `?DateTime` | Required | If the invoice has a status of `draft`, this will be the time that the invoice will be eligible to be issued, otherwise it will be `null`. If `auto-issue` is true, the invoice will automatically begin issuing at this time. | getEligibleToIssueAt(): ?\DateTime | setEligibleToIssueAt(?\DateTime eligibleToIssueAt): void |
| `customerTaxId` | [`?CustomerTaxId`](../../doc/models/customer-tax-id.md) | Required | - | getCustomerTaxId(): ?CustomerTaxId | setCustomerTaxId(?CustomerTaxId customerTaxId): void |
| `memo` | `?string` | Required | Free-form text which is available on the invoice PDF and the Orb invoice portal. | getMemo(): ?string | setMemo(?string memo): void |
| `creditNotes` | [`CreditNoteSummary[]`](../../doc/models/credit-note-summary.md) | Required | A list of credit notes associated with the invoice | getCreditNotes(): array | setCreditNotes(array creditNotes): void |
| `paymentAttempts` | [`PaymentAttempt[]`](../../doc/models/payment-attempt.md) | Required | A list of payment attempts associated with the invoice | getPaymentAttempts(): array | setPaymentAttempts(array paymentAttempts): void |
| `discount` | `?array` | Required | This field is deprecated in favor of `discounts`. If a `discounts` list is provided, the first discount in the list will be returned. If the list is empty, `None` will be returned. | getDiscount(): ?array | setDiscount(?array discount): void |
| `discounts` | array<[PercentageDiscount](../../doc/models/percentage-discount.md)\|[AmountDiscount](../../doc/models/amount-discount.md)\|[TrialDiscount](../../doc/models/trial-discount.md)\|Tiered[PercentageDiscount](../../doc/models/percentage-discount.md)> | Required | - | getDiscounts(): array | setDiscounts(array discounts): void |
| `minimum` | [`?Minimum`](../../doc/models/minimum.md) | Required | - | getMinimum(): ?Minimum | setMinimum(?Minimum minimum): void |
| `minimumAmount` | `?string` | Required | - | getMinimumAmount(): ?string | setMinimumAmount(?string minimumAmount): void |
| `maximum` | [`?Maximum`](../../doc/models/maximum.md) | Required | - | getMaximum(): ?Maximum | setMaximum(?Maximum maximum): void |
| `maximumAmount` | `?string` | Required | - | getMaximumAmount(): ?string | setMaximumAmount(?string maximumAmount): void |
| `lineItems` | [`InvoiceLineItem[]`](../../doc/models/invoice-line-item.md) | Required | The breakdown of prices in this invoice. | getLineItems(): array | setLineItems(array lineItems): void |
| `subtotal` | `string` | Required | The total before any discounts and minimums are applied. | getSubtotal(): string | setSubtotal(string subtotal): void |
| `invoiceDate` | `DateTime` | Required | The scheduled date of the invoice | getInvoiceDate(): \DateTime | setInvoiceDate(\DateTime invoiceDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\InvoiceBuilder;
use ApiReferenceLib\Models\Builders\AutoCollectionBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\CustomerMinifiedBuilder;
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

$invoice = InvoiceBuilder::init(
    [
        'key0' => 'metadata7',
        'key1' => 'metadata8',
        'key2' => 'metadata9'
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
    'id6',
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
    Status1::SYNCED,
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
    ->hostedInvoiceUrl('hosted_invoice_url2')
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
    ->memo('memo0')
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
    ->build();
```

