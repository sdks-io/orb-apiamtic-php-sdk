
# License Usage by External Id Query Params

Query parameters for GET /v1/licenses/external_licenses/<external_license_id>/usage

The external_license_id is provided as a path parameter.
Requires subscription_id to identify which subscription the license belongs to.

## Structure

`LicenseUsageByExternalIdQueryParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `startDate` | `?DateTime` | Optional | Start date for the usage period (YYYY-MM-DD). Defaults to start of current billing period. | getStartDate(): ?\DateTime | setStartDate(?\DateTime startDate): void |
| `endDate` | `?DateTime` | Optional | End date for the usage period (YYYY-MM-DD). Defaults to end of current billing period. | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `groupBy` | `?string` | Optional | How to group the results. Valid values: 'license', 'day'. Can be combined (e.g., 'license,day'). | getGroupBy(): ?string | setGroupBy(?string groupBy): void |
| `cursor` | `?string` | Optional | Pagination cursor from a previous request. | getCursor(): ?string | setCursor(?string cursor): void |
| `limit` | `?int` | Optional | Maximum number of rows in the response data (default 20, max 100).<br><br>**Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` | getLimit(): ?int | setLimit(?int limit): void |
| `subscriptionId` | `string` | Required | The subscription ID to get license usage for. | getSubscriptionId(): string | setSubscriptionId(string subscriptionId): void |
| `licenseTypeId` | `string` | Required | The license type ID to filter licenses by. | getLicenseTypeId(): string | setLicenseTypeId(string licenseTypeId): void |

## Example

```php
use ApiReferenceLib\Models\Builders\LicenseUsageByExternalIdQueryParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;

$licenseUsageByExternalIdQueryParams = LicenseUsageByExternalIdQueryParamsBuilder::init(
    'subscription_id2',
    'license_type_id6'
)
    ->startDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->endDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->groupBy('group_by2')
    ->cursor('cursor6')
    ->limit(20)
    ->build();
```

