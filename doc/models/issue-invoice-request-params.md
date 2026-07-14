
# Issue Invoice Request Params

## Structure

`IssueInvoiceRequestParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `synchronous` | `?bool` | Optional | If true, the invoice will be issued synchronously. If false, the invoice will be issued asynchronously. The synchronous option is only available for invoices that have no usage fees. If the invoice is configured to sync to an external provider, a successful response from this endpoint guarantees the invoice is present in the provider.<br><br>**Default**: `false` | getSynchronous(): ?bool | setSynchronous(?bool synchronous): void |

## Example

```php
use ApiReferenceLib\Models\Builders\IssueInvoiceRequestParamsBuilder;

$issueInvoiceRequestParams = IssueInvoiceRequestParamsBuilder::init()
    ->synchronous(true)
    ->build();
```

