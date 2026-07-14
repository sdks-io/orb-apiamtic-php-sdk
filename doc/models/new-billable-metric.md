
# New Billable Metric

## Structure

`NewBillableMetric`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `?array<string,string>` | Optional | User-specified key/value pairs for the resource. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): ?array | setMetadata(?array metadata): void |
| `sql` | `string` | Required | A sql string defining the metric. | getSql(): string | setSql(string sql): void |
| `name` | `string` | Required | The name of the metric. | getName(): string | setName(string name): void |
| `itemId` | `string` | Required | The id of the item | getItemId(): string | setItemId(string itemId): void |
| `description` | `?string` | Required | A description of the metric. | getDescription(): ?string | setDescription(?string description): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewBillableMetricBuilder;

$newBillableMetric = NewBillableMetricBuilder::init(
    'SELECT sum(bytes_downloaded) FROM events WHERE download_speed = \'fast\'',
    'Bytes downloaded',
    'item_id8'
)
    ->metadata(
        [
            'key0' => 'metadata5'
        ]
    )
    ->description('Sum of bytes downloaded in fast mode')
    ->build();
```

