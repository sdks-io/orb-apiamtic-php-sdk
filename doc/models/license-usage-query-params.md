
# License Usage Query Params

Base query parameters for license usage endpoints.
Contains common parameters like date range, grouping, and pagination.

## Structure

`LicenseUsageQueryParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `startDate` | `?DateTime` | Optional | Start date for the usage period (YYYY-MM-DD). Defaults to start of current billing period. | getStartDate(): ?\DateTime | setStartDate(?\DateTime startDate): void |
| `endDate` | `?DateTime` | Optional | End date for the usage period (YYYY-MM-DD). Defaults to end of current billing period. | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `groupBy` | `?string` | Optional | How to group the results. Valid values: 'license', 'day'. Can be combined (e.g., 'license,day'). | getGroupBy(): ?string | setGroupBy(?string groupBy): void |
| `cursor` | `?string` | Optional | Pagination cursor from a previous request. | getCursor(): ?string | setCursor(?string cursor): void |
| `limit` | `?int` | Optional | Maximum number of rows in the response data (default 20, max 100).<br><br>**Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` | getLimit(): ?int | setLimit(?int limit): void |

## Example

```php
use ApiReferenceLib\Models\Builders\LicenseUsageQueryParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;

$licenseUsageQueryParams = LicenseUsageQueryParamsBuilder::init()
    ->startDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->endDate(DateTimeHelper::fromSimpleDate('2016-03-13'))
    ->groupBy('group_by8')
    ->cursor('cursor2')
    ->limit(20)
    ->build();
```

