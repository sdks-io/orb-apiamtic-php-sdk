
# New Customer

## Structure

`NewCustomer`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `?array<string,string>` | Optional | User-specified key/value pairs for the resource. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): ?array | setMetadata(?array metadata): void |
| `name` | `string` | Required | The full name of the customer<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `500` | getName(): string | setName(string name): void |
| `email` | `string` | Required | A valid customer email, to be used for notifications. When Orb triggers payment through a payment gateway, this email will be used for any automatically issued receipts.<br><br>**Constraints**: *Maximum Length*: `500` | getEmail(): string | setEmail(string email): void |
| `timezone` | `?string` | Optional | A timezone identifier from the IANA timezone database, such as `"America/Los_Angeles"`. This defaults to your account's timezone if not set. This cannot be changed after customer creation. | getTimezone(): ?string | setTimezone(?string timezone): void |
| `externalCustomerId` | `?string` | Optional | An optional user-defined ID for this customer resource, used throughout the system as an alias for this Customer. Use this field to identify a customer by an existing identifier in your system. | getExternalCustomerId(): ?string | setExternalCustomerId(?string externalCustomerId): void |
| `paymentProviderId` | `?string` | Optional | The ID of this customer in an external payments solution, such as Stripe. This is used for creating charges or invoices in the external system via Orb. | getPaymentProviderId(): ?string | setPaymentProviderId(?string paymentProviderId): void |
| `paymentProvider` | [`?string(PaymentProvider1)`](../../doc/models/payment-provider-1.md) | Optional | This is used for creating charges or invoices in an external system via Orb. When not in test mode, the connection must first be configured in the Orb webapp. | getPaymentProvider(): ?string | setPaymentProvider(?string paymentProvider): void |
| `shippingAddress` | [`?AddressInput`](../../doc/models/address-input.md) | Optional | - | getShippingAddress(): ?AddressInput | setShippingAddress(?AddressInput shippingAddress): void |
| `billingAddress` | [`?AddressInput`](../../doc/models/address-input.md) | Optional | - | getBillingAddress(): ?AddressInput | setBillingAddress(?AddressInput billingAddress): void |
| `currency` | `?string` | Optional | An ISO 4217 currency string used for the customer's invoices and balance. If not set at creation time, will be set at subscription creation time. | getCurrency(): ?string | setCurrency(?string currency): void |
| `taxId` | [`?CustomerTaxId`](../../doc/models/customer-tax-id.md) | Optional | - | getTaxId(): ?CustomerTaxId | setTaxId(?CustomerTaxId taxId): void |
| `autoCollection` | `?bool` | Optional | Used to determine if invoices for this customer will automatically attempt to charge a saved payment method, if available. This parameter defaults to `True` when a payment provider is provided on customer creation. | getAutoCollection(): ?bool | setAutoCollection(?bool autoCollection): void |
| `autoIssuance` | `?bool` | Optional | Used to determine if invoices for this customer will be automatically issued. If true, invoices will be automatically issued. If false, invoices will require manual approval. If `null` is specified, the customer's auto issuance setting will be inherited from the account-level setting. | getAutoIssuance(): ?bool | setAutoIssuance(?bool autoIssuance): void |
| `emailDelivery` | `?bool` | Optional | - | getEmailDelivery(): ?bool | setEmailDelivery(?bool emailDelivery): void |
| `taxConfiguration` | `?array` | Optional | - | getTaxConfiguration(): ?array | setTaxConfiguration(?array taxConfiguration): void |
| `reportingConfiguration` | [`?NewReportingConfiguration`](../../doc/models/new-reporting-configuration.md) | Optional | - | getReportingConfiguration(): ?NewReportingConfiguration | setReportingConfiguration(?NewReportingConfiguration reportingConfiguration): void |
| `accountingSyncConfiguration` | [`?NewAccountingSyncConfiguration`](../../doc/models/new-accounting-sync-configuration.md) | Optional | - | getAccountingSyncConfiguration(): ?NewAccountingSyncConfiguration | setAccountingSyncConfiguration(?NewAccountingSyncConfiguration accountingSyncConfiguration): void |
| `additionalEmails` | `?(string[])` | Optional | Additional email addresses for this customer. If populated, these email addresses will be CC'd for customer communications. The total number of email addresses (including the primary email) cannot exceed 50. | getAdditionalEmails(): ?array | setAdditionalEmails(?array additionalEmails): void |
| `hierarchy` | [`?CustomerHierarchyConfig`](../../doc/models/customer-hierarchy-config.md) | Optional | The hierarchical relationships for this customer. | getHierarchy(): ?CustomerHierarchyConfig | setHierarchy(?CustomerHierarchyConfig hierarchy): void |
| `paymentConfiguration` | [`?PaymentConfiguration`](../../doc/models/payment-configuration.md) | Optional | Payment configuration for the customer, applicable when using Orb Invoicing with a supported payment provider such as Stripe. | getPaymentConfiguration(): ?PaymentConfiguration | setPaymentConfiguration(?PaymentConfiguration paymentConfiguration): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewCustomerBuilder;
use ApiReferenceLib\Models\PaymentProvider1;

$newCustomer = NewCustomerBuilder::init(
    'name0',
    'email6'
)
    ->metadata(
        [
            'key0' => 'metadata7'
        ]
    )
    ->timezone('timezone0')
    ->externalCustomerId('external_customer_id6')
    ->paymentProviderId('payment_provider_id0')
    ->paymentProvider(PaymentProvider1::STRIPE_CHARGE)
    ->build();
```

