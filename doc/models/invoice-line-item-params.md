
# Invoice Line Item Params

## Structure

`InvoiceLineItemParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `startDate` | `DateTime` | Required | A date string to specify the line item's start date in the customer's timezone. | getStartDate(): \DateTime | setStartDate(\DateTime startDate): void |
| `endDate` | `DateTime` | Required | A date string to specify the line item's end date in the customer's timezone. | getEndDate(): \DateTime | setEndDate(\DateTime endDate): void |
| `quantity` | `float` | Required | The number of units on the line item | getQuantity(): float | setQuantity(float quantity): void |
| `name` | `string` | Required | The name of the line item. | getName(): string | setName(string name): void |
| `itemId` | `string` | Required | - | getItemId(): string | setItemId(string itemId): void |
| `modelType` | `string` | Required, Constant | **Value**: `'unit'` | getModelType(): string | setModelType(string modelType): void |
| `unitConfig` | [`UnitConfig`](../../doc/models/unit-config.md) | Required | Configuration for unit pricing | getUnitConfig(): UnitConfig | setUnitConfig(UnitConfig unitConfig): void |

## Example

```php
use ApiReferenceLib\Models\Builders\InvoiceLineItemParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\UnitConfigBuilder;

$invoiceLineItemParams = InvoiceLineItemParamsBuilder::init(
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
)->build();
```

