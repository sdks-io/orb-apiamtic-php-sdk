
# Api Pagination Params

## Structure

`ApiPaginationParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `limit` | `?int` | Optional | The number of items to fetch. Defaults to 20.<br><br>**Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` | getLimit(): ?int | setLimit(?int limit): void |
| `cursor` | `?string` | Optional | Cursor for pagination. This can be populated by the `next_cursor` value returned from the initial request. | getCursor(): ?string | setCursor(?string cursor): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ApiPaginationParamsBuilder;

$apiPaginationParams = ApiPaginationParamsBuilder::init()
    ->limit(20)
    ->cursor('cursor6')
    ->build();
```

