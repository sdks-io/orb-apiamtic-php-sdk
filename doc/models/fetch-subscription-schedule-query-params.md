
# Fetch Subscription Schedule Query Params

## Structure

`FetchSubscriptionScheduleQueryParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `limit` | `?int` | Optional | The number of items to fetch. Defaults to 20.<br><br>**Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` | getLimit(): ?int | setLimit(?int limit): void |
| `cursor` | `?string` | Optional | Cursor for pagination. This can be populated by the `next_cursor` value returned from the initial request. | getCursor(): ?string | setCursor(?string cursor): void |
| `startDateGte` | `?DateTime` | Optional | - | getStartDateGte(): ?\DateTime | setStartDateGte(?\DateTime startDateGte): void |
| `startDateGt` | `?DateTime` | Optional | - | getStartDateGt(): ?\DateTime | setStartDateGt(?\DateTime startDateGt): void |
| `startDateLt` | `?DateTime` | Optional | - | getStartDateLt(): ?\DateTime | setStartDateLt(?\DateTime startDateLt): void |
| `startDateLte` | `?DateTime` | Optional | - | getStartDateLte(): ?\DateTime | setStartDateLte(?\DateTime startDateLte): void |

## Example

```php
use ApiReferenceLib\Models\Builders\FetchSubscriptionScheduleQueryParamsBuilder;

$fetchSubscriptionScheduleQueryParams = FetchSubscriptionScheduleQueryParamsBuilder::init()
    ->limit(20)
    ->cursor('cursor2')
    ->startDateGte(Liquid error: Value cannot be null. (Parameter 'key'))
    ->startDateGt(Liquid error: Value cannot be null. (Parameter 'key'))
    ->startDateLt(Liquid error: Value cannot be null. (Parameter 'key'))
    ->build();
```

