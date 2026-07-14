
# New Item

## Structure

`NewItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `?array<string,string>` | Optional | User-specified key/value pairs for the resource. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): ?array | setMetadata(?array metadata): void |
| `name` | `string` | Required | The name of the item. | getName(): string | setName(string name): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewItemBuilder;

$newItem = NewItemBuilder::init(
    'API requests'
)
    ->metadata(
        [
            'key0' => 'metadata3'
        ]
    )
    ->build();
```

