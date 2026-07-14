
# Event Search Criteria

## Structure

`EventSearchCriteria`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `eventIds` | `string[]` | Required | This is an explicit array of IDs to filter by. Note that an event's ID is the idempotency_key that was originally used for ingestion, and this only supports events that have not been amended. Values in this array will be treated case sensitively.<br><br>**Constraints**: *Minimum Items*: `1`, *Maximum Items*: `500` | getEventIds(): array | setEventIds(array eventIds): void |
| `timeframeStart` | `?DateTime` | Optional | The start of the timeframe, inclusive, in which to search events. If not specified, the one week ago is used. | getTimeframeStart(): ?\DateTime | setTimeframeStart(?\DateTime timeframeStart): void |
| `timeframeEnd` | `?DateTime` | Optional | The end of the timeframe, exclusive, in which to search events. If not specified, the current time is used. | getTimeframeEnd(): ?\DateTime | setTimeframeEnd(?\DateTime timeframeEnd): void |

## Example

```php
use ApiReferenceLib\Models\Builders\EventSearchCriteriaBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;

$eventSearchCriteria = EventSearchCriteriaBuilder::init(
    [
        'event_ids7',
        'event_ids6'
    ]
)
    ->timeframeStart(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->timeframeEnd(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->build();
```

