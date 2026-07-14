
# List Subscriptions Query Params

## Structure

`ListSubscriptionsQueryParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `limit` | `?int` | Optional | The number of items to fetch. Defaults to 20.<br><br>**Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` | getLimit(): ?int | setLimit(?int limit): void |
| `cursor` | `?string` | Optional | Cursor for pagination. This can be populated by the `next_cursor` value returned from the initial request. | getCursor(): ?string | setCursor(?string cursor): void |
| `customerId` | `?string` | Optional | - | getCustomerId(): ?string | setCustomerId(?string customerId): void |
| `customerId1` | `?(string[])` | Optional | - | getCustomerId1(): ?array | setCustomerId1(?array customerId1): void |
| `externalCustomerId` | `?string` | Optional | - | getExternalCustomerId(): ?string | setExternalCustomerId(?string externalCustomerId): void |
| `externalCustomerId1` | `?(string[])` | Optional | - | getExternalCustomerId1(): ?array | setExternalCustomerId1(?array externalCustomerId1): void |
| `planId` | `?string` | Optional | - | getPlanId(): ?string | setPlanId(?string planId): void |
| `externalPlanId` | `?string` | Optional | - | getExternalPlanId(): ?string | setExternalPlanId(?string externalPlanId): void |
| `status` | [`?string(Status13)`](../../doc/models/status-13.md) | Optional | - | getStatus(): ?string | setStatus(?string status): void |
| `status1` | [`?(string(Status14)[])`](../../doc/models/status-14.md) | Optional | - | getStatus1(): ?array | setStatus1(?array status1): void |
| `createdAtGte` | `?DateTime` | Optional | - | getCreatedAtGte(): ?\DateTime | setCreatedAtGte(?\DateTime createdAtGte): void |
| `createdAtGt` | `?DateTime` | Optional | - | getCreatedAtGt(): ?\DateTime | setCreatedAtGt(?\DateTime createdAtGt): void |
| `createdAtLt` | `?DateTime` | Optional | - | getCreatedAtLt(): ?\DateTime | setCreatedAtLt(?\DateTime createdAtLt): void |
| `createdAtLte` | `?DateTime` | Optional | - | getCreatedAtLte(): ?\DateTime | setCreatedAtLte(?\DateTime createdAtLte): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ListSubscriptionsQueryParamsBuilder;

$listSubscriptionsQueryParams = ListSubscriptionsQueryParamsBuilder::init()
    ->limit(20)
    ->cursor('cursor4')
    ->customerId('customer_id0')
    ->customerId1(
        [
            'customer_id_15'
        ]
    )
    ->externalCustomerId('external_customer_id8')
    ->build();
```

