
# Fetch License by External Id

## Structure

`FetchLicenseByExternalId`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `subscriptionId` | `string` | Required | The ID of the subscription to fetch the license for. | getSubscriptionId(): string | setSubscriptionId(string subscriptionId): void |
| `licenseTypeId` | `string` | Required | The ID of the license type to fetch the license for. | getLicenseTypeId(): string | setLicenseTypeId(string licenseTypeId): void |

## Example

```php
use ApiReferenceLib\Models\Builders\FetchLicenseByExternalIdBuilder;

$fetchLicenseByExternalId = FetchLicenseByExternalIdBuilder::init(
    'subscription_id6',
    'license_type_id0'
)->build();
```

