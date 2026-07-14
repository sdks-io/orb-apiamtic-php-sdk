
# Map Item Request Params

A list of external connections to map an item to. Note that passing `null` will clear existing mappings.
Orb requires that you pass the full list of mappings; this list will replace the existing item mappings.

## Structure

`MapItemRequestParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `?array<string,string>` | Optional | User-specified key/value pairs for the resource. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): ?array | setMetadata(?array metadata): void |
| `name` | `?string` | Optional | - | getName(): ?string | setName(?string name): void |
| `externalConnections` | [`?(ItemExternalConnection[])`](../../doc/models/item-external-connection.md) | Optional | - | getExternalConnections(): ?array | setExternalConnections(?array externalConnections): void |

## Example

```php
use ApiReferenceLib\Models\Builders\MapItemRequestParamsBuilder;
use ApiReferenceLib\Models\Builders\ItemExternalConnectionBuilder;
use ApiReferenceLib\Models\ExternalConnectionName;
use ApiReferenceLib\ApiHelper;

$mapItemRequestParams = MapItemRequestParamsBuilder::init()
    ->metadata(
        [
            'key0' => 'metadata1',
            'key1' => 'metadata2'
        ]
    )
    ->name('name2')
    ->externalConnections(
        [
            ItemExternalConnectionBuilder::init(
                ExternalConnectionName::QUICKBOOKS,
                'external_entity_id6'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            ItemExternalConnectionBuilder::init(
                ExternalConnectionName::QUICKBOOKS,
                'external_entity_id6'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->build();
```

