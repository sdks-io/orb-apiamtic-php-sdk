
# Customer

A customer is a buyer of your products, and the other party to the billing relationship.

In Orb, customers are assigned system generated identifiers automatically, but it's often desirable to have these
match existing identifiers in your system. To avoid having to denormalize Orb ID information, you can pass in an
`external_customer_id` with your own identifier. See
[Customer ID Aliases](/events-and-metrics/customer-aliases) for further information about how these
aliases work in Orb.

In addition to having an identifier in your system, a customer may exist in a payment provider solution like
Stripe. Use the `payment_provider_id` and the `payment_provider` enum field to express this mapping.

A customer also has a timezone (from the standard [IANA timezone database](https://www.iana.org/time-zones)), which
defaults to your account's timezone. See [Timezone localization](/essentials/timezones) for
information on what this timezone parameter influences within Orb.

*This model accepts additional fields of type array.*

## Structure

`Customer`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `array<string,string>` | Required | User specified key-value pairs for the resource. If not present, this defaults to an empty dictionary. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): array | setMetadata(array metadata): void |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `externalCustomerId` | `?string` | Required | An optional user-defined ID for this customer resource, used throughout the system as an alias for this Customer. Use this field to identify a customer by an existing identifier in your system. | getExternalCustomerId(): ?string | setExternalCustomerId(?string externalCustomerId): void |
| `name` | `string` | Required | The full name of the customer | getName(): string | setName(string name): void |
| `email` | `string` | Required | A valid customer email, to be used for notifications. When Orb triggers payment through a payment gateway, this email will be used for any automatically issued receipts. | getEmail(): string | setEmail(string email): void |
| `timezone` | `string` | Required | A timezone identifier from the IANA timezone database, such as "America/Los_Angeles". This "defaults to your account's timezone if not set. This cannot be changed after customer creation. | getTimezone(): string | setTimezone(string timezone): void |
| `paymentProviderId` | `?string` | Required | The ID of this customer in an external payments solution, such as Stripe. This is used for creating charges or invoices in the external system via Orb. | getPaymentProviderId(): ?string | setPaymentProviderId(?string paymentProviderId): void |
| `paymentProvider` | [`?string(PaymentProvider1)`](../../doc/models/payment-provider-1.md) | Required | This is used for creating charges or invoices in an external system via Orb. When not in test mode, the connection must first be configured in the Orb webapp. | getPaymentProvider(): ?string | setPaymentProvider(?string paymentProvider): void |
| `createdAt` | `DateTime` | Required | - | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `shippingAddress` | [`?Address`](../../doc/models/address.md) | Required | - | getShippingAddress(): ?Address | setShippingAddress(?Address shippingAddress): void |
| `billingAddress` | [`?Address`](../../doc/models/address.md) | Required | - | getBillingAddress(): ?Address | setBillingAddress(?Address billingAddress): void |
| `balance` | `string` | Required | The customer's current balance in their currency. | getBalance(): string | setBalance(string balance): void |
| `currency` | `?string` | Required | - | getCurrency(): ?string | setCurrency(?string currency): void |
| `taxId` | [`?CustomerTaxId`](../../doc/models/customer-tax-id.md) | Required | - | getTaxId(): ?CustomerTaxId | setTaxId(?CustomerTaxId taxId): void |
| `autoCollection` | `bool` | Required | - | getAutoCollection(): bool | setAutoCollection(bool autoCollection): void |
| `exemptFromAutomatedTax` | `?bool` | Required | - | getExemptFromAutomatedTax(): ?bool | setExemptFromAutomatedTax(?bool exemptFromAutomatedTax): void |
| `emailDelivery` | `bool` | Required | - | getEmailDelivery(): bool | setEmailDelivery(bool emailDelivery): void |
| `autoIssuance` | `?bool` | Required | Whether invoices for this customer should be automatically issued. If true, invoices will be automatically issued. If false, invoices will require manual approval. If null, inherits the account-level setting. | getAutoIssuance(): ?bool | setAutoIssuance(?bool autoIssuance): void |
| `additionalEmails` | `string[]` | Required | - | getAdditionalEmails(): array | setAdditionalEmails(array additionalEmails): void |
| `portalUrl` | `?string` | Required | Deprecated. Returns the URL of the most recent non-expired portal link, or null. When the account has opted into customer portal sessions, this field always returns null. Use POST /v1/customers/{id}/portal_sessions to mint short-lived portal session URLs. | getPortalUrl(): ?string | setPortalUrl(?string portalUrl): void |
| `accountingSyncConfiguration` | [`?AccountingSyncConfiguration`](../../doc/models/accounting-sync-configuration.md) | Optional | - | getAccountingSyncConfiguration(): ?AccountingSyncConfiguration | setAccountingSyncConfiguration(?AccountingSyncConfiguration accountingSyncConfiguration): void |
| `reportingConfiguration` | [`?ReportingConfiguration`](../../doc/models/reporting-configuration.md) | Optional | - | getReportingConfiguration(): ?ReportingConfiguration | setReportingConfiguration(?ReportingConfiguration reportingConfiguration): void |
| `paymentConfiguration` | [`?PaymentConfiguration`](../../doc/models/payment-configuration.md) | Optional | Payment configuration for the customer, applicable when using Orb Invoicing with a supported payment provider such as Stripe. | getPaymentConfiguration(): ?PaymentConfiguration | setPaymentConfiguration(?PaymentConfiguration paymentConfiguration): void |
| `defaultPaymentMethod` | [`?PaymentMethod`](../../doc/models/payment-method.md) | Optional | The customer's default payment method, or null if none is set. | getDefaultPaymentMethod(): ?PaymentMethod | setDefaultPaymentMethod(?PaymentMethod defaultPaymentMethod): void |
| `hierarchy` | [`CustomerHierarchy2`](../../doc/models/customer-hierarchy-2.md) | Required | The hierarchical relationships for this customer. | getHierarchy(): CustomerHierarchy2 | setHierarchy(CustomerHierarchy2 hierarchy): void |
| `automaticTaxEnabled` | `?bool` | Optional | Whether automatic tax calculation is enabled for this customer. This field is nullable for backwards compatibility but will always return a boolean value. | getAutomaticTaxEnabled(): ?bool | setAutomaticTaxEnabled(?bool automaticTaxEnabled): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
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

$customer = CustomerBuilder::init(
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
    ->build();
```

