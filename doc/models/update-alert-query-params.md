
# Update Alert Query Params

## Structure

`UpdateAlertQueryParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `subscriptionId` | `?string` | Optional | Used to update the status of a plan alert scoped to this subscription_id | getSubscriptionId(): ?string | setSubscriptionId(?string subscriptionId): void |

## Example

```php
use ApiReferenceLib\Models\Builders\UpdateAlertQueryParamsBuilder;

$updateAlertQueryParams = UpdateAlertQueryParamsBuilder::init()
    ->subscriptionId('subscription_id6')
    ->build();
```

