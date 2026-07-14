
# Update Subscription Params

## Structure

`UpdateSubscriptionParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `?array<string,string>` | Optional | User-specified key/value pairs for the resource. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): ?array | setMetadata(?array metadata): void |
| `defaultInvoiceMemo` | `?string` | Optional | Determines the default memo on this subscription's invoices. Note that if this is not provided, it is determined by the plan configuration. | getDefaultInvoiceMemo(): ?string | setDefaultInvoiceMemo(?string defaultInvoiceMemo): void |
| `autoCollection` | `?bool` | Optional | Determines whether issued invoices for this subscription will automatically be charged with the saved payment method on the due date. This property defaults to the plan's behavior. | getAutoCollection(): ?bool | setAutoCollection(?bool autoCollection): void |
| `autoIssuance` | `?bool` | Optional | Used to determine if invoices for this subscription will be automatically issued. If true, invoices will be automatically issued. If false, invoices will require manual approval. If `null` is specified, this defaults to the behavior configured for this customer. | getAutoIssuance(): ?bool | setAutoIssuance(?bool autoIssuance): void |
| `netTerms` | `?int` | Optional | Determines the difference between the invoice issue date for subscription invoices as the date that they are due. A value of `0` here represents that the invoice is due on issue, whereas a value of `30` represents that the customer has a month to pay the invoice. | getNetTerms(): ?int | setNetTerms(?int netTerms): void |
| `invoicingThreshold` | `?string` | Optional | When this subscription's accrued usage reaches this threshold, an invoice will be issued for the subscription. If not specified, invoices will only be issued at the end of the billing period. | getInvoicingThreshold(): ?string | setInvoicingThreshold(?string invoicingThreshold): void |

## Example

```php
use ApiReferenceLib\Models\Builders\UpdateSubscriptionParamsBuilder;

$updateSubscriptionParams = UpdateSubscriptionParamsBuilder::init()
    ->metadata(
        [
            'key0' => 'metadata7'
        ]
    )
    ->defaultInvoiceMemo('default_invoice_memo0')
    ->autoCollection(false)
    ->autoIssuance(false)
    ->netTerms(108)
    ->invoicingThreshold('10.00')
    ->build();
```

