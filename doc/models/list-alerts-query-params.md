
# List Alerts Query Params

## Structure

`ListAlertsQueryParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `limit` | `?int` | Optional | The number of items to fetch. Defaults to 20.<br><br>**Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` | getLimit(): ?int | setLimit(?int limit): void |
| `cursor` | `?string` | Optional | Cursor for pagination. This can be populated by the `next_cursor` value returned from the initial request. | getCursor(): ?string | setCursor(?string cursor): void |
| `customerId` | `?string` | Optional | Fetch alerts scoped to this customer_id | getCustomerId(): ?string | setCustomerId(?string customerId): void |
| `externalCustomerId` | `?string` | Optional | Fetch alerts scoped to this external_customer_id | getExternalCustomerId(): ?string | setExternalCustomerId(?string externalCustomerId): void |
| `subscriptionId` | `?string` | Optional | Fetch alerts scoped to this subscription_id | getSubscriptionId(): ?string | setSubscriptionId(?string subscriptionId): void |
| `createdAtGte` | `?DateTime` | Optional | - | getCreatedAtGte(): ?\DateTime | setCreatedAtGte(?\DateTime createdAtGte): void |
| `createdAtGt` | `?DateTime` | Optional | - | getCreatedAtGt(): ?\DateTime | setCreatedAtGt(?\DateTime createdAtGt): void |
| `createdAtLt` | `?DateTime` | Optional | - | getCreatedAtLt(): ?\DateTime | setCreatedAtLt(?\DateTime createdAtLt): void |
| `createdAtLte` | `?DateTime` | Optional | - | getCreatedAtLte(): ?\DateTime | setCreatedAtLte(?\DateTime createdAtLte): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ListAlertsQueryParamsBuilder;

$listAlertsQueryParams = ListAlertsQueryParamsBuilder::init()
    ->limit(20)
    ->cursor('cursor4')
    ->customerId('customer_id0')
    ->externalCustomerId('external_customer_id8')
    ->subscriptionId('subscription_id2')
    ->build();
```

