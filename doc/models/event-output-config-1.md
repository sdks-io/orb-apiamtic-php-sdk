
# Event Output Config 1

Configuration for event_output pricing

## Structure

`EventOutputConfig1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `unitRatingKey` | `string` | Required | The key in the event data to extract the unit rate from.<br><br>**Constraints**: *Minimum Length*: `1` | getUnitRatingKey(): string | setUnitRatingKey(string unitRatingKey): void |
| `groupingKey` | `?string` | Optional | An optional key in the event data to group by (e.g., event ID). All events will also be grouped by their unit rate. | getGroupingKey(): ?string | setGroupingKey(?string groupingKey): void |
| `defaultUnitRate` | `?string` | Optional | If provided, this amount will be used as the unit rate when an event does not have a value for the `unit_rating_key`. If not provided, events missing a unit rate will be ignored. | getDefaultUnitRate(): ?string | setDefaultUnitRate(?string defaultUnitRate): void |

## Example

```php
use ApiReferenceLib\Models\Builders\EventOutputConfig1Builder;

$eventOutputConfig1 = EventOutputConfig1Builder::init(
    'unit_rating_key6'
)
    ->groupingKey('grouping_key8')
    ->defaultUnitRate('default_unit_rate6')
    ->build();
```

