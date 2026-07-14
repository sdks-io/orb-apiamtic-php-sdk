
# Update Invoice Request Params

## Structure

`UpdateInvoiceRequestParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `?array<string,string>` | Optional | User-specified key/value pairs for the resource. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): ?array | setMetadata(?array metadata): void |
| `netTerms` | `?int` | Optional | The net terms determines the due date of the invoice. Due date is calculated based on the invoice or issuance date, depending on the account's configured due date calculation method. A value of '0' here represents that the invoice is due on issue, whereas a value of '30' represents that the customer has 30 days to pay the invoice. Do not set this field if you want to set a custom due date.<br><br>**Constraints**: `>= 0` | getNetTerms(): ?int | setNetTerms(?int netTerms): void |
| `dueDate` | DateTime\|null | Optional | This is a container for one-of cases. | getDueDate(): ?\DateTime | setDueDate(?\DateTime dueDate): void |
| `invoiceDate` | DateTime\|null | Optional | This is a container for one-of cases. | getInvoiceDate(): ?\DateTime | setInvoiceDate(?\DateTime invoiceDate): void |
| `autoCollection` | `?bool` | Optional | Determines whether this invoice will automatically attempt to charge a saved payment method, if any. Can only be modified on draft invoices. If not specified, the invoice's existing setting is unchanged. | getAutoCollection(): ?bool | setAutoCollection(?bool autoCollection): void |

## Example

```php
use ApiReferenceLib\Models\Builders\UpdateInvoiceRequestParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;

$updateInvoiceRequestParams = UpdateInvoiceRequestParamsBuilder::init()
    ->metadata(
        [
            'key0' => 'metadata1',
            'key1' => 'metadata2',
            'key2' => 'metadata3'
        ]
    )
    ->netTerms(0)
    ->dueDate(
        DateTimeHelper::fromSimpleDateRequired('2023-09-22')
    )
    ->invoiceDate(
        DateTimeHelper::fromSimpleDateRequired('2023-09-22')
    )
    ->autoCollection(false)
    ->build();
```

