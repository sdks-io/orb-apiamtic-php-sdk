
# List Invoices Params

## Structure

`ListInvoicesParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `customerId` | `?string` | Optional | - | getCustomerId(): ?string | setCustomerId(?string customerId): void |
| `externalCustomerId` | `?string` | Optional | - | getExternalCustomerId(): ?string | setExternalCustomerId(?string externalCustomerId): void |
| `subscriptionId` | `?string` | Optional | - | getSubscriptionId(): ?string | setSubscriptionId(?string subscriptionId): void |
| `status` | [`?string(Status1)`](../../doc/models/status-1.md) | Optional | - | getStatus(): ?string | setStatus(?string status): void |
| `status1` | [`?(string(Status11)[])`](../../doc/models/status-11.md) | Optional | - | getStatus1(): ?array | setStatus1(?array status1): void |
| `dueDateWindow` | `?string` | Optional | Filters invoices by their due dates within a specific time range in the past. Specify the range as a number followed by 'd' (days) or 'm' (months). For example, '7d' filters invoices due in the last 7 days, and '2m' filters those due in the last 2 months. | getDueDateWindow(): ?string | setDueDateWindow(?string dueDateWindow): void |
| `dateType` | [`?string(DateType)`](../../doc/models/date-type.md) | Optional | **Default**: `DateType::INVOICE_DATE` | getDateType(): ?string | setDateType(?string dateType): void |
| `dueDate` | `?DateTime` | Optional | - | getDueDate(): ?\DateTime | setDueDate(?\DateTime dueDate): void |
| `dueDateGt` | `?DateTime` | Optional | - | getDueDateGt(): ?\DateTime | setDueDateGt(?\DateTime dueDateGt): void |
| `dueDateLt` | `?DateTime` | Optional | - | getDueDateLt(): ?\DateTime | setDueDateLt(?\DateTime dueDateLt): void |
| `amount` | `?string` | Optional | - | getAmount(): ?string | setAmount(?string amount): void |
| `amountGt` | `?string` | Optional | - | getAmountGt(): ?string | setAmountGt(?string amountGt): void |
| `amountLt` | `?string` | Optional | - | getAmountLt(): ?string | setAmountLt(?string amountLt): void |
| `isRecurring` | `?bool` | Optional | - | getIsRecurring(): ?bool | setIsRecurring(?bool isRecurring): void |
| `limit` | `?int` | Optional | The number of items to fetch. Defaults to 20.<br><br>**Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` | getLimit(): ?int | setLimit(?int limit): void |
| `cursor` | `?string` | Optional | Cursor for pagination. This can be populated by the `next_cursor` value returned from the initial request. | getCursor(): ?string | setCursor(?string cursor): void |
| `invoiceDateGte` | `?DateTime` | Optional | - | getInvoiceDateGte(): ?\DateTime | setInvoiceDateGte(?\DateTime invoiceDateGte): void |
| `invoiceDateGt` | `?DateTime` | Optional | - | getInvoiceDateGt(): ?\DateTime | setInvoiceDateGt(?\DateTime invoiceDateGt): void |
| `invoiceDateLt` | `?DateTime` | Optional | - | getInvoiceDateLt(): ?\DateTime | setInvoiceDateLt(?\DateTime invoiceDateLt): void |
| `invoiceDateLte` | `?DateTime` | Optional | - | getInvoiceDateLte(): ?\DateTime | setInvoiceDateLte(?\DateTime invoiceDateLte): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ListInvoicesParamsBuilder;
use ApiReferenceLib\Models\Status1;
use ApiReferenceLib\Models\Status11;
use ApiReferenceLib\Models\DateType;

$listInvoicesParams = ListInvoicesParamsBuilder::init()
    ->customerId('customer_id2')
    ->externalCustomerId('external_customer_id0')
    ->subscriptionId('subscription_id4')
    ->status(Status1::PAID)
    ->status1(
        [
            Status11::VOID,
            Status11::DRAFT,
            Status11::ISSUED
        ]
    )
    ->dateType(DateType::INVOICE_DATE)
    ->limit(20)
    ->build();
```

