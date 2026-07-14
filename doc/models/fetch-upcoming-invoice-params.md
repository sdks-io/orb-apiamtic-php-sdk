
# Fetch Upcoming Invoice Params

## Structure

`FetchUpcomingInvoiceParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `subscriptionId` | `string` | Required | - | getSubscriptionId(): string | setSubscriptionId(string subscriptionId): void |

## Example

```php
use ApiReferenceLib\Models\Builders\FetchUpcomingInvoiceParamsBuilder;

$fetchUpcomingInvoiceParams = FetchUpcomingInvoiceParamsBuilder::init(
    'subscription_id2'
)->build();
```

