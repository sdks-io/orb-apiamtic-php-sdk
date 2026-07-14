
# List Plans Query Params

## Structure

`ListPlansQueryParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `limit` | `?int` | Optional | The number of items to fetch. Defaults to 20.<br><br>**Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` | getLimit(): ?int | setLimit(?int limit): void |
| `cursor` | `?string` | Optional | Cursor for pagination. This can be populated by the `next_cursor` value returned from the initial request. | getCursor(): ?string | setCursor(?string cursor): void |
| `status` | [`?string(Status10)`](../../doc/models/status-10.md) | Optional | The plan status to filter to ('active', 'archived', or 'draft'). | getStatus(): ?string | setStatus(?string status): void |
| `createdAtGte` | `?DateTime` | Optional | - | getCreatedAtGte(): ?\DateTime | setCreatedAtGte(?\DateTime createdAtGte): void |
| `createdAtGt` | `?DateTime` | Optional | - | getCreatedAtGt(): ?\DateTime | setCreatedAtGt(?\DateTime createdAtGt): void |
| `createdAtLt` | `?DateTime` | Optional | - | getCreatedAtLt(): ?\DateTime | setCreatedAtLt(?\DateTime createdAtLt): void |
| `createdAtLte` | `?DateTime` | Optional | - | getCreatedAtLte(): ?\DateTime | setCreatedAtLte(?\DateTime createdAtLte): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ListPlansQueryParamsBuilder;
use ApiReferenceLib\Models\Status10;

$listPlansQueryParams = ListPlansQueryParamsBuilder::init()
    ->limit(20)
    ->cursor('cursor6')
    ->status(Status10::ACTIVE)
    ->createdAtGte(Liquid error: Value cannot be null. (Parameter 'key'))
    ->createdAtGt(Liquid error: Value cannot be null. (Parameter 'key'))
    ->build();
```

