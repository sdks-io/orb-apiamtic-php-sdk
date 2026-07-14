
# Invoice Summarys

*This model accepts additional fields of type array.*

## Structure

`InvoiceSummarys`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`InvoiceSummary[]`](../../doc/models/invoice-summary.md) | Required | - | getData(): array | setData(array data): void |
| `paginationMetadata` | [`PaginationMetadata`](../../doc/models/pagination-metadata.md) | Required | - | getPaginationMetadata(): PaginationMetadata | setPaginationMetadata(PaginationMetadata paginationMetadata): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\InvoiceSummarysBuilder;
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
use ApiReferenceLib\Models\Builders\PaginationMetadataBuilder;

$invoiceSummarys = InvoiceSummarysBuilder::init(
    [
        InvoiceSummaryBuilder::init(
            [
                'key0' => 'metadata7',
                'key1' => 'metadata6'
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
            'id0',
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
            ->memo('memo4')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    PaginationMetadataBuilder::init(
        false
    )
        ->nextCursor('next_cursor2')
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build()
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

