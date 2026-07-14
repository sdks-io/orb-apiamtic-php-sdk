
# Dimensional Price Group

A dimensional price group is used to partition the result of a billable metric by a set of dimensions. Prices in a
price group must specify the partition used to derive their usage.

*This model accepts additional fields of type array.*

## Structure

`DimensionalPriceGroup`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `array<string,string>` | Required | User specified key-value pairs for the resource. If not present, this defaults to an empty dictionary. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): array | setMetadata(array metadata): void |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `name` | `string` | Required | The name of the dimensional price group | getName(): string | setName(string name): void |
| `externalDimensionalPriceGroupId` | `?string` | Required | An alias for the dimensional price group | getExternalDimensionalPriceGroupId(): ?string | setExternalDimensionalPriceGroupId(?string externalDimensionalPriceGroupId): void |
| `dimensions` | `string[]` | Required | The dimensions that this dimensional price group is defined over<br><br>**Constraints**: *Minimum Items*: `1` | getDimensions(): array | setDimensions(array dimensions): void |
| `billableMetricId` | `string` | Required | The billable metric associated with this dimensional price group. All prices associated with this dimensional price group will be computed using this billable metric. | getBillableMetricId(): string | setBillableMetricId(string billableMetricId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\DimensionalPriceGroupBuilder;
use ApiReferenceLib\ApiHelper;

$dimensionalPriceGroup = DimensionalPriceGroupBuilder::init(
    [
        'key0' => 'metadata7',
        'key1' => 'metadata8'
    ],
    'id6',
    'name6',
    [
        'region',
        'instance_type'
    ],
    'billable_metric_id6'
)
    ->externalDimensionalPriceGroupId('my_dimensional_price_group_id')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

