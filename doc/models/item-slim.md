
# Item Slim

A minimal representation of an Item containing only the essential identifying information.

*This model accepts additional fields of type array.*

## Structure

`ItemSlim`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | The Orb-assigned unique identifier for the item. | getId(): string | setId(string id): void |
| `name` | `string` | Required | The name of the item. | getName(): string | setName(string name): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ItemSlimBuilder;
use ApiReferenceLib\ApiHelper;

$itemSlim = ItemSlimBuilder::init(
    'id2',
    'name2'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

