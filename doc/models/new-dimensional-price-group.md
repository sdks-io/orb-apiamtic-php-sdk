
# New Dimensional Price Group

## Structure

`NewDimensionalPriceGroup`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `?array<string,string>` | Optional | User-specified key/value pairs for the resource. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): ?array | setMetadata(?array metadata): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `externalDimensionalPriceGroupId` | `?string` | Optional | - | getExternalDimensionalPriceGroupId(): ?string | setExternalDimensionalPriceGroupId(?string externalDimensionalPriceGroupId): void |
| `dimensions` | `string[]` | Required | The set of keys (in order) used to disambiguate prices in the group.<br><br>**Constraints**: *Minimum Items*: `1`, *Unique Items Required* | getDimensions(): array | setDimensions(array dimensions): void |
| `billableMetricId` | `string` | Required | - | getBillableMetricId(): string | setBillableMetricId(string billableMetricId): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewDimensionalPriceGroupBuilder;

$newDimensionalPriceGroup = NewDimensionalPriceGroupBuilder::init(
    'name8',
    [
        'region',
        'instance_type'
    ],
    'billable_metric_id8'
)
    ->metadata(
        [
            'key0' => 'metadata5',
            'key1' => 'metadata4'
        ]
    )
    ->externalDimensionalPriceGroupId('external_dimensional_price_group_id2')
    ->build();
```

