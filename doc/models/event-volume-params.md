
# Event Volume Params

## Structure

`EventVolumeParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `limit` | `?int` | Optional | The number of items to fetch. Defaults to 20.<br><br>**Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` | getLimit(): ?int | setLimit(?int limit): void |
| `cursor` | `?string` | Optional | Cursor for pagination. This can be populated by the `next_cursor` value returned from the initial request. | getCursor(): ?string | setCursor(?string cursor): void |
| `timeframeStart` | `DateTime` | Required | The start of the timeframe, inclusive, in which to return event volume. All datetime values are converted to UTC time. If the specified time isn't hour-aligned, the response includes the event volume count for the hour the time falls in. | getTimeframeStart(): \DateTime | setTimeframeStart(\DateTime timeframeStart): void |
| `timeframeEnd` | `?DateTime` | Optional | The end of the timeframe, exclusive, in which to return event volume. If not specified, the current time is used. All datetime values are converted to UTC time.If the specified time isn't hour-aligned, the response includes the event volumecount for the hour the time falls in. | getTimeframeEnd(): ?\DateTime | setTimeframeEnd(?\DateTime timeframeEnd): void |

## Example

```php
use ApiReferenceLib\Models\Builders\EventVolumeParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;

$eventVolumeParams = EventVolumeParamsBuilder::init(
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->limit(20)
    ->cursor('cursor2')
    ->timeframeEnd(DateTimeHelper::fromRfc3339DateTime('2024-10-11T06:00:00Z'))
    ->build();
```

