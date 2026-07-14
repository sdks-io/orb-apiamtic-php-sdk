
# Invoice Minified

*This model accepts additional fields of type array.*

## Structure

`InvoiceMinified`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `invoiceNumber` | `string` | Required | - | getInvoiceNumber(): string | setInvoiceNumber(string invoiceNumber): void |
| `status` | [`string(Status1)`](../../doc/models/status-1.md) | Required | - | getStatus(): string | setStatus(string status): void |
| `customer` | [`CustomerMinified`](../../doc/models/customer-minified.md) | Required | - | getCustomer(): CustomerMinified | setCustomer(CustomerMinified customer): void |
| `subscription` | [`?SubscriptionMinified`](../../doc/models/subscription-minified.md) | Required | - | getSubscription(): ?SubscriptionMinified | setSubscription(?SubscriptionMinified subscription): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\InvoiceMinifiedBuilder;
use ApiReferenceLib\Models\Status1;
use ApiReferenceLib\Models\Builders\CustomerMinifiedBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\SubscriptionMinifiedBuilder;

$invoiceMinified = InvoiceMinifiedBuilder::init(
    'id2',
    'invoice_number6',
    Status1::DRAFT,
    CustomerMinifiedBuilder::init(
        'id0'
    )
        ->externalCustomerId('external_customer_id6')
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build()
)
    ->subscription(
        SubscriptionMinifiedBuilder::init(
            'VDGsT23osdLb84KD'
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

