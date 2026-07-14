
# Events

*This model accepts additional fields of type array.*

## Structure

`Events`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`Event[]`](../../doc/models/event.md) | Required | - | getData(): array | setData(array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\EventsBuilder;
use ApiReferenceLib\Models\Builders\EventBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Utils\DateTimeHelper;

$events = EventsBuilder::init(
    [
        EventBuilder::init(
            'id0',
            'event_name2',
            ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'),
            DateTimeHelper::fromRfc3339DateTimeRequired('2020-12-09T16:09:53Z'),
            false
        )
            ->customerId('customer_id8')
            ->externalCustomerId('external_customer_id6')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

