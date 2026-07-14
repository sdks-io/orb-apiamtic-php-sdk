
# Create Invoice Line Item Params

## Structure

`CreateInvoiceLineItemParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `startDate` | `DateTime` | Required | A date string to specify the line item's start date in the customer's timezone. | getStartDate(): \DateTime | setStartDate(\DateTime startDate): void |
| `endDate` | `DateTime` | Required | A date string to specify the line item's end date in the customer's timezone. | getEndDate(): \DateTime | setEndDate(\DateTime endDate): void |
| `quantity` | `float` | Required | The number of units on the line item | getQuantity(): float | setQuantity(float quantity): void |
| `invoiceId` | `string` | Required | The id of the Invoice to add this line item. | getInvoiceId(): string | setInvoiceId(string invoiceId): void |
| `name` | `?string` | Optional | The name to use for the line item. If `item_id` is not provided, Orb will search for an item with this name. If found, that item will be associated with the line item. If not found, a new item will be created with this name. If `item_id` is provided, this name will be used for the line item, but the item association will be based on `item_id`. At least one of `name` or `item_id` must be provided. | getName(): ?string | setName(?string name): void |
| `amount` | `string` | Required | The total amount in the invoice's currency to add to the line item. | getAmount(): string | setAmount(string amount): void |
| `itemId` | `?string` | Optional | The id of the item to associate with this line item. If provided without `name`, the item's name will be used for the price/line item. If provided with `name`, the item will be associated but `name` will be used for the line item. At least one of `name` or `item_id` must be provided. | getItemId(): ?string | setItemId(?string itemId): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CreateInvoiceLineItemParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;

$createInvoiceLineItemParams = CreateInvoiceLineItemParamsBuilder::init(
    DateTimeHelper::fromSimpleDateRequired('2023-09-22'),
    DateTimeHelper::fromSimpleDateRequired('2023-09-22'),
    1,
    '4khy3nwzktxv7',
    '12.00'
)
    ->name('Item Name')
    ->itemId('4khy3nwzktxv7')
    ->build();
```

