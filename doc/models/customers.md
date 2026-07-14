
# Customers

*This model accepts additional fields of type array.*

## Structure

`Customers`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`Customer[]`](../../doc/models/customer.md) | Required | - | getData(): array | setData(array data): void |
| `paginationMetadata` | [`PaginationMetadata`](../../doc/models/pagination-metadata.md) | Required | - | getPaginationMetadata(): PaginationMetadata | setPaginationMetadata(PaginationMetadata paginationMetadata): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CustomersBuilder;
use ApiReferenceLib\Models\Builders\CustomerBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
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
use ApiReferenceLib\Models\Builders\PaginationMetadataBuilder;

$customers = CustomersBuilder::init(
    [
        CustomerBuilder::init(
            [
                'key0' => 'metadata7',
                'key1' => 'metadata6'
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
                'additional_emails8'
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
            ->portalUrl('portal_url4')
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

