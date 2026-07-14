
# License Api Resource

*This model accepts additional fields of type array.*

## Structure

`LicenseApiResource`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `subscriptionId` | `string` | Required | - | getSubscriptionId(): string | setSubscriptionId(string subscriptionId): void |
| `licenseTypeId` | `string` | Required | - | getLicenseTypeId(): string | setLicenseTypeId(string licenseTypeId): void |
| `externalLicenseId` | `string` | Required | - | getExternalLicenseId(): string | setExternalLicenseId(string externalLicenseId): void |
| `status` | [`string(Status7)`](../../doc/models/status-7.md) | Required | - | getStatus(): string | setStatus(string status): void |
| `startDate` | `DateTime` | Required | - | getStartDate(): \DateTime | setStartDate(\DateTime startDate): void |
| `endDate` | `?DateTime` | Required | - | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\LicenseApiResourceBuilder;
use ApiReferenceLib\Models\Status7;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$licenseApiResource = LicenseApiResourceBuilder::init(
    'id0',
    'subscription_id0',
    'license_type_id4',
    'external_license_id8',
    Status7::ACTIVE,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

