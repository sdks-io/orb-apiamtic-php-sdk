
# List Subscription Changes Query Params

## Structure

`ListSubscriptionChangesQueryParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `limit` | `?int` | Optional | The number of items to fetch. Defaults to 20.<br><br>**Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` | getLimit(): ?int | setLimit(?int limit): void |
| `cursor` | `?string` | Optional | Cursor for pagination. This can be populated by the `next_cursor` value returned from the initial request. | getCursor(): ?string | setCursor(?string cursor): void |
| `customerId` | `?string` | Optional | - | getCustomerId(): ?string | setCustomerId(?string customerId): void |
| `externalCustomerId` | `?string` | Optional | - | getExternalCustomerId(): ?string | setExternalCustomerId(?string externalCustomerId): void |
| `status` | [`?string(Status12)`](../../doc/models/status-12.md) | Optional | - | getStatus(): ?string | setStatus(?string status): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ListSubscriptionChangesQueryParamsBuilder;
use ApiReferenceLib\Models\Status12;

$listSubscriptionChangesQueryParams = ListSubscriptionChangesQueryParamsBuilder::init()
    ->limit(20)
    ->cursor('cursor4')
    ->customerId('customer_id0')
    ->externalCustomerId('external_customer_id8')
    ->status(Status12::APPLIED)
    ->build();
```

