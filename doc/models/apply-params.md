
# Apply Params

## Structure

`ApplyParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `previouslyCollectedAmount` | `?string` | Optional | Amount already collected to apply to the customer's balance. If mark_as_paid is also provided, credit the difference to the customer's balance. | getPreviouslyCollectedAmount(): ?string | setPreviouslyCollectedAmount(?string previouslyCollectedAmount): void |
| `markAsPaid` | `?bool` | Optional | Mark all pending invoices that are payable as paid. If amount is also provided, mark as paid and credit the difference to the customer's balance. | getMarkAsPaid(): ?bool | setMarkAsPaid(?bool markAsPaid): void |
| `description` | `?string` | Optional | Description to apply to the balance transaction representing this credit. | getDescription(): ?string | setDescription(?string description): void |
| `paymentReceivedDate` | `?DateTime` | Optional | A date string to specify the date the payment was received. Only applicable when mark_as_paid is true. If not provided, defaults to the current date. | getPaymentReceivedDate(): ?\DateTime | setPaymentReceivedDate(?\DateTime paymentReceivedDate): void |
| `paymentExternalId` | `?string` | Optional | An optional external ID to associate with the payment. Only applicable when mark_as_paid is true. | getPaymentExternalId(): ?string | setPaymentExternalId(?string paymentExternalId): void |
| `paymentNotes` | `?string` | Optional | Optional notes about the payment. Only applicable when mark_as_paid is true. | getPaymentNotes(): ?string | setPaymentNotes(?string paymentNotes): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ApplyParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;

$applyParams = ApplyParamsBuilder::init()
    ->previouslyCollectedAmount('previously_collected_amount2')
    ->markAsPaid(false)
    ->description('description4')
    ->paymentReceivedDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->paymentExternalId('payment_external_id6')
    ->build();
```

