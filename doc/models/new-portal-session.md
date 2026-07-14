
# New Portal Session

## Structure

`NewPortalSession`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `expiresInMinutes` | `?int` | Optional | Duration in minutes until the portal session expires. Defaults to 60. Maximum 180.<br><br>**Default**: `60`<br><br>**Constraints**: `>= 1`, `<= 180` | getExpiresInMinutes(): ?int | setExpiresInMinutes(?int expiresInMinutes): void |
| `invalidateExisting` | `?bool` | Optional | When true (default), creating this session soft-deletes any other active portal sessions for the customer. Set to false to allow concurrent sessions — useful when minting portal links for multiple authenticated end-users at once. The customer's permanent portal link (if any) is never invalidated by this.<br><br>**Default**: `true` | getInvalidateExisting(): ?bool | setInvalidateExisting(?bool invalidateExisting): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewPortalSessionBuilder;

$newPortalSession = NewPortalSessionBuilder::init()
    ->expiresInMinutes(60)
    ->invalidateExisting(true)
    ->build();
```

