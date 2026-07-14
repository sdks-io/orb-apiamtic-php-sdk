
# Item

The Item resource represents a sellable product or good. Items are associated with all line items, billable metrics,
and prices and are used for defining external sync behavior for invoices and tax calculation purposes.

*This model accepts additional fields of type array.*

## Structure

`Item`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `array<string,string>` | Required | User specified key-value pairs for the resource. If not present, this defaults to an empty dictionary. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): array | setMetadata(array metadata): void |
| `id` | `string` | Required | The Orb-assigned unique identifier for the item. | getId(): string | setId(string id): void |
| `name` | `string` | Required | The name of the item. | getName(): string | setName(string name): void |
| `createdAt` | `DateTime` | Required | The time at which the item was created. | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `externalConnections` | [`ItemExternalConnection[]`](../../doc/models/item-external-connection.md) | Required | A list of external connections for this item, used to sync with external invoicing and tax systems. | getExternalConnections(): array | setExternalConnections(array externalConnections): void |
| `archivedAt` | `?DateTime` | Optional | The time at which the item was archived. If null, the item is not archived. | getArchivedAt(): ?\DateTime | setArchivedAt(?\DateTime archivedAt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ItemBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\ItemExternalConnectionBuilder;
use ApiReferenceLib\Models\ExternalConnectionName;
use ApiReferenceLib\ApiHelper;

$item = ItemBuilder::init(
    [
        'key0' => 'metadata9',
        'key1' => 'metadata8'
    ],
    'id2',
    'name2',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    [
        ItemExternalConnectionBuilder::init(
            ExternalConnectionName::QUICKBOOKS,
            'external_entity_id6'
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->archivedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

