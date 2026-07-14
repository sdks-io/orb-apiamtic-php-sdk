
# Edit Dimensional Price Group

## Structure

`EditDimensionalPriceGroup`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `?array<string,string>` | Optional | User-specified key/value pairs for the resource. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): ?array | setMetadata(?array metadata): void |
| `externalDimensionalPriceGroupId` | `?string` | Optional | An optional user-defined ID for this dimensional price group resource, used throughout the system as an alias for this dimensional price group. Use this field to identify a dimensional price group by an existing identifier in your system. | getExternalDimensionalPriceGroupId(): ?string | setExternalDimensionalPriceGroupId(?string externalDimensionalPriceGroupId): void |

## Example

```php
use ApiReferenceLib\Models\Builders\EditDimensionalPriceGroupBuilder;

$editDimensionalPriceGroup = EditDimensionalPriceGroupBuilder::init()
    ->metadata(
        [
            'key0' => 'metadata3'
        ]
    )
    ->externalDimensionalPriceGroupId('external_dimensional_price_group_id6')
    ->build();
```

