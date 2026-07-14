
# Create One Off Invoice Params

## Structure

`CreateOneOffInvoiceParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `?array<string,string>` | Optional | User-specified key/value pairs for the resource. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): ?array | setMetadata(?array metadata): void |
| `customerId` | `?string` | Optional | The id of the `Customer` to create this invoice for. One of `customer_id` and `external_customer_id` are required. | getCustomerId(): ?string | setCustomerId(?string customerId): void |
| `externalCustomerId` | `?string` | Optional | The `external_customer_id` of the `Customer` to create this invoice for. One of `customer_id` and `external_customer_id` are required. | getExternalCustomerId(): ?string | setExternalCustomerId(?string externalCustomerId): void |
| `currency` | `string` | Required | An ISO 4217 currency string. Must be the same as the customer's currency if it is set. | getCurrency(): string | setCurrency(string currency): void |
| `memo` | `?string` | Optional | An optional memo to attach to the invoice. If no memo is provided, we will attach the default memo | getMemo(): ?string | setMemo(?string memo): void |
| `willAutoIssue` | `?bool` | Optional | When true, this invoice will be submitted for issuance upon creation. When false, the resulting invoice will require manual review to issue. Defaulted to false.<br><br>**Default**: `false` | getWillAutoIssue(): ?bool | setWillAutoIssue(?bool willAutoIssue): void |
| `invoiceDate` | DateTime | Required | This is a container for one-of cases. | getInvoiceDate(): \DateTime | setInvoiceDate(\DateTime invoiceDate): void |
| `netTerms` | `?int` | Optional | The net terms determines the due date of the invoice. Due date is calculated based on the invoice or issuance date, depending on the account's configured due date calculation method. A value of '0' here represents that the invoice is due on issue, whereas a value of '30' represents that the customer has 30 days to pay the invoice. Do not set this field if you want to set a custom due date.<br><br>**Constraints**: `>= 0` | getNetTerms(): ?int | setNetTerms(?int netTerms): void |
| `dueDate` | DateTime\|null | Optional | This is a container for one-of cases. | getDueDate(): ?\DateTime | setDueDate(?\DateTime dueDate): void |
| `lineItems` | [`InvoiceLineItemParams[]`](../../doc/models/invoice-line-item-params.md) | Required | **Constraints**: *Minimum Items*: `1` | getLineItems(): array | setLineItems(array lineItems): void |
| `discount` | `?array` | Optional | An optional discount to attach to the invoice. | getDiscount(): ?array | setDiscount(?array discount): void |
| `autoCollection` | `?bool` | Optional | Determines whether this invoice will automatically attempt to charge a saved payment method, if any. If not specified, the invoice inherits the customer's auto_collection setting. | getAutoCollection(): ?bool | setAutoCollection(?bool autoCollection): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CreateOneOffInvoiceParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\InvoiceLineItemParamsBuilder;
use ApiReferenceLib\Models\Builders\UnitConfigBuilder;

$createOneOffInvoiceParams = CreateOneOffInvoiceParamsBuilder::init(
    'USD',
    DateTimeHelper::fromSimpleDateRequired('2025-09-22'),
    [
        InvoiceLineItemParamsBuilder::init(
            DateTimeHelper::fromSimpleDateRequired('2023-09-22'),
            DateTimeHelper::fromSimpleDateRequired('2023-09-22'),
            1,
            'Line Item Name',
            '4khy3nwzktxv7',
            UnitConfigBuilder::init(
                'unit_amount6'
            )
                ->prorated(false)
                ->build()
        )->build()
    ]
)
    ->metadata(
        [
            'key0' => 'metadata1',
            'key1' => 'metadata0',
            'key2' => 'metadata9'
        ]
    )
    ->customerId('4khy3nwzktxv7')
    ->externalCustomerId('external-customer-id')
    ->memo('An optional memo for my invoice.')
    ->willAutoIssue(false)
    ->netTerms(0)
    ->dueDate(
        
    )
    ->build();
```

