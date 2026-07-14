
# Update Metric Request Params

## Structure

`UpdateMetricRequestParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `?array<string,string>` | Optional | User-specified key/value pairs for the resource. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): ?array | setMetadata(?array metadata): void |

## Example

```php
use ApiReferenceLib\Models\Builders\UpdateMetricRequestParamsBuilder;

$updateMetricRequestParams = UpdateMetricRequestParamsBuilder::init()
    ->metadata(
        [
            'key0' => 'metadata3'
        ]
    )
    ->build();
```

