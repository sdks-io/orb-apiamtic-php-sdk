
# List Licenses Params

## Structure

`ListLicensesParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `limit` | `?int` | Optional | The number of items to fetch. Defaults to 20.<br><br>**Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` | getLimit(): ?int | setLimit(?int limit): void |
| `cursor` | `?string` | Optional | Cursor for pagination. This can be populated by the `next_cursor` value returned from the initial request. | getCursor(): ?string | setCursor(?string cursor): void |
| `subscriptionId` | `string` | Required | - | getSubscriptionId(): string | setSubscriptionId(string subscriptionId): void |
| `licenseTypeId` | `?string` | Optional | - | getLicenseTypeId(): ?string | setLicenseTypeId(?string licenseTypeId): void |
| `externalLicenseId` | `?string` | Optional | - | getExternalLicenseId(): ?string | setExternalLicenseId(?string externalLicenseId): void |
| `status` | [`?string(Status7)`](../../doc/models/status-7.md) | Optional | - | getStatus(): ?string | setStatus(?string status): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ListLicensesParamsBuilder;
use ApiReferenceLib\Models\Status7;

$listLicensesParams = ListLicensesParamsBuilder::init(
    'subscription_id6'
)
    ->limit(20)
    ->cursor('cursor0')
    ->licenseTypeId('license_type_id0')
    ->externalLicenseId('external_license_id2')
    ->status(Status7::ACTIVE)
    ->build();
```

