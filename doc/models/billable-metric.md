
# Billable Metric

The Metric resource represents a calculation of a quantity based on events.
Metrics are defined by the query that transforms raw usage events into meaningful values for your customers.

*This model accepts additional fields of type array.*

## Structure

`BillableMetric`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `array<string,string>` | Required | User specified key-value pairs for the resource. If not present, this defaults to an empty dictionary. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): array | setMetadata(array metadata): void |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `description` | `?string` | Required | - | getDescription(): ?string | setDescription(?string description): void |
| `status` | [`string(Status)`](../../doc/models/status.md) | Required | - | getStatus(): string | setStatus(string status): void |
| `item` | [`Item`](../../doc/models/item.md) | Required | The Item resource represents a sellable product or good. Items are associated with all line items, billable metrics,<br>and prices and are used for defining external sync behavior for invoices and tax calculation purposes. | getItem(): Item | setItem(Item item): void |
| `parameterDefinitions` | `?(array[])` | Optional | - | getParameterDefinitions(): ?array | setParameterDefinitions(?array parameterDefinitions): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\BillableMetricBuilder;
use ApiReferenceLib\Models\Status;
use ApiReferenceLib\Models\Builders\ItemBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\ItemExternalConnectionBuilder;
use ApiReferenceLib\Models\ExternalConnectionName;
use ApiReferenceLib\ApiHelper;

$billableMetric = BillableMetricBuilder::init(
    [
        'key0' => 'metadata1',
        'key1' => 'metadata2',
        'key2' => 'metadata3'
    ],
    'id2',
    'name2',
    Status::ARCHIVED,
    ItemBuilder::init(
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
        ->build()
)
    ->description('description2')
    ->parameterDefinitions(
        [
            ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'),
            ApiHelper::deserialize('{"key1":"val1","key2":"val2"}')
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

