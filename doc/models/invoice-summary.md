
# Invoice Summary

#InvoiceApiResourceWithoutLineItems

*This model accepts additional fields of type array.*

## Structure

`InvoiceSummary`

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
| `invoiceDate` | `DateTime` | Required | The scheduled date of the invoice | getInvoiceDate(): \DateTime | setInvoiceDate(\DateTime invoiceDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\InvoiceSummaryBuilder;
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
use ApiReferenceLib\Models\Builders\SubscriptionMinifiedBuilder;
use ApiReferenceLib\Models\Builders\AddressBuilder;
use ApiReferenceLib\Models\Builders\CustomerTaxIdBuilder;
use ApiReferenceLib\Models\Country;
use ApiReferenceLib\Models\Type5;

$invoiceSummary = InvoiceSummaryBuilder::init(
    [
        'key0' => 'metadata5'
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
    InvoiceSource::PARTIAL,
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
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

