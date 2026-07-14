
# Edit Customer

## Structure

`EditCustomer`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `?array<string,string>` | Optional | User-specified key/value pairs for the resource. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): ?array | setMetadata(?array metadata): void |
| `name` | `?string` | Optional | The full name of the customer | getName(): ?string | setName(?string name): void |
| `email` | `?string` | Optional | A valid customer email, to be used for invoicing and notifications. | getEmail(): ?string | setEmail(?string email): void |
| `paymentProviderId` | `?string` | Optional | The ID of this customer in an external payments solution, such as Stripe. This is used for creating charges or invoices in the external system via Orb. | getPaymentProviderId(): ?string | setPaymentProviderId(?string paymentProviderId): void |
| `paymentProvider` | [`?string(PaymentProvider1)`](../../doc/models/payment-provider-1.md) | Optional | This is used for creating charges or invoices in an external system via Orb. When not in test mode:<br><br>- the connection must first be configured in the Orb webapp.<br>- if the provider is an invoicing provider (`stripe_invoice`, `quickbooks`, `bill.com`, `netsuite`), any product mappings must first be configured with the Orb team. | getPaymentProvider(): ?string | setPaymentProvider(?string paymentProvider): void |
| `shippingAddress` | [`?AddressInput`](../../doc/models/address-input.md) | Optional | - | getShippingAddress(): ?AddressInput | setShippingAddress(?AddressInput shippingAddress): void |
| `billingAddress` | [`?AddressInput`](../../doc/models/address-input.md) | Optional | - | getBillingAddress(): ?AddressInput | setBillingAddress(?AddressInput billingAddress): void |
| `currency` | `?string` | Optional | An ISO 4217 currency string used for the customer's invoices and balance. This can only be set if the customer does not already have a currency configured. If not set at creation or update time, it will be set at subscription creation time. | getCurrency(): ?string | setCurrency(?string currency): void |
| `taxId` | [`?CustomerTaxId`](../../doc/models/customer-tax-id.md) | Optional | - | getTaxId(): ?CustomerTaxId | setTaxId(?CustomerTaxId taxId): void |
| `autoCollection` | `?bool` | Optional | Used to determine if invoices for this customer will automatically attempt to charge a saved payment method, if available. This parameter defaults to `True` when a payment provider is provided on customer creation. | getAutoCollection(): ?bool | setAutoCollection(?bool autoCollection): void |
| `autoIssuance` | `?bool` | Optional | Used to determine if invoices for this customer will be automatically issued. If true, invoices will be automatically issued. If false, invoices will require manual approval.If `null` is specified, the customer's auto issuance setting will be inherited from the account-level setting. | getAutoIssuance(): ?bool | setAutoIssuance(?bool autoIssuance): void |
| `additionalEmails` | `?(string[])` | Optional | Additional email addresses for this customer. If populated, these email addresses will be CC'd for customer communications. The total number of email addresses (including the primary email) cannot exceed 50.<br><br>**Constraints**: *Unique Items Required* | getAdditionalEmails(): ?array | setAdditionalEmails(?array additionalEmails): void |
| `emailDelivery` | `?bool` | Optional | - | getEmailDelivery(): ?bool | setEmailDelivery(?bool emailDelivery): void |
| `taxConfiguration` | `?array` | Optional | - | getTaxConfiguration(): ?array | setTaxConfiguration(?array taxConfiguration): void |
| `reportingConfiguration` | [`?NewReportingConfiguration`](../../doc/models/new-reporting-configuration.md) | Optional | - | getReportingConfiguration(): ?NewReportingConfiguration | setReportingConfiguration(?NewReportingConfiguration reportingConfiguration): void |
| `accountingSyncConfiguration` | [`?NewAccountingSyncConfiguration`](../../doc/models/new-accounting-sync-configuration.md) | Optional | - | getAccountingSyncConfiguration(): ?NewAccountingSyncConfiguration | setAccountingSyncConfiguration(?NewAccountingSyncConfiguration accountingSyncConfiguration): void |
| `externalCustomerId` | `?string` | Optional | The external customer ID. This can only be set if the customer has no existing external customer ID. Since this action may change usage quantities for all existing subscriptions, it is disallowed if the customer has issued invoices with usage line items and subject to the same restrictions as backdated subscription creation. | getExternalCustomerId(): ?string | setExternalCustomerId(?string externalCustomerId): void |
| `hierarchy` | [`?CustomerHierarchyConfig`](../../doc/models/customer-hierarchy-config.md) | Optional | The hierarchical relationships for this customer. | getHierarchy(): ?CustomerHierarchyConfig | setHierarchy(?CustomerHierarchyConfig hierarchy): void |
| `paymentConfiguration` | [`?PaymentConfiguration`](../../doc/models/payment-configuration.md) | Optional | Payment configuration for the customer, applicable when using Orb Invoicing with a supported payment provider such as Stripe. | getPaymentConfiguration(): ?PaymentConfiguration | setPaymentConfiguration(?PaymentConfiguration paymentConfiguration): void |
| `defaultPaymentMethodId` | `?string` | Optional | The Orb ID of the payment method to set as this customer's default. Pass `null` to clear the customer's default payment method. | getDefaultPaymentMethodId(): ?string | setDefaultPaymentMethodId(?string defaultPaymentMethodId): void |

## Example

```php
use ApiReferenceLib\Models\Builders\EditCustomerBuilder;
use ApiReferenceLib\Models\PaymentProvider1;

$editCustomer = EditCustomerBuilder::init()
    ->metadata(
        [
            'key0' => 'metadata9'
        ]
    )
    ->name('name4')
    ->email('email2')
    ->paymentProviderId('payment_provider_id6')
    ->paymentProvider(PaymentProvider1::NETSUITE)
    ->build();
```

