
# Ingest Request Body

## Structure

`IngestRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `events` | [`IngestEvent[]`](../../doc/models/ingest-event.md) | Required | - | getEvents(): array | setEvents(array events): void |

## Example

```php
use ApiReferenceLib\Models\Builders\IngestRequestBodyBuilder;
use ApiReferenceLib\Models\Builders\IngestEventBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$ingestRequestBody = IngestRequestBodyBuilder::init(
    [
        IngestEventBuilder::init(
            'event_name2',
            DateTimeHelper::fromRfc3339DateTimeRequired('2020-12-09T16:09:53Z'),
            ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'),
            'idempotency_key6'
        )
            ->customerId('customer_id8')
            ->externalCustomerId('external_customer_id6')
            ->build()
    ]
)->build();
```

