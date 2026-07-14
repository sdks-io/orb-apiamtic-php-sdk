
# New Backfill

## Structure

`NewBackfill`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `replaceExistingEvents` | `?bool` | Optional | If true, replaces all existing events in the timeframe with the newly ingested events. If false, adds the newly ingested events to the existing events.<br><br>**Default**: `true` | getReplaceExistingEvents(): ?bool | setReplaceExistingEvents(?bool replaceExistingEvents): void |
| `timeframeStart` | `DateTime` | Required | The (inclusive) start of the usage timeframe affected by this backfill. By default, Orb allows backfills up to 31 days in duration at a time. Reach out to discuss extending this limit and your use case. | getTimeframeStart(): \DateTime | setTimeframeStart(\DateTime timeframeStart): void |
| `timeframeEnd` | `DateTime` | Required | The (exclusive) end of the usage timeframe affected by this backfill. By default, Orb allows backfills up to 31 days in duration at a time. Reach out to discuss extending this limit and your use case. | getTimeframeEnd(): \DateTime | setTimeframeEnd(\DateTime timeframeEnd): void |
| `closeTime` | `?DateTime` | Optional | The time at which no more events will be accepted for this backfill. The backfill will automatically begin reflecting throughout Orb at the close time. If not specified, it will default to 1 day after the creation of the backfill. | getCloseTime(): ?\DateTime | setCloseTime(?\DateTime closeTime): void |
| `customerId` | `?string` | Optional | The Orb-generated ID of the customer to which this backfill is scoped. Omitting this field will scope the backfill to all customers. | getCustomerId(): ?string | setCustomerId(?string customerId): void |
| `externalCustomerId` | `?string` | Optional | The external customer ID of the customer to which this backfill is scoped. Omitting this field will scope the backfill to all customers. | getExternalCustomerId(): ?string | setExternalCustomerId(?string externalCustomerId): void |
| `deprecationFilter` | `?string` | Optional | A boolean [computed property](/extensibility/advanced-metrics#computed-properties) used to filter the set of events to deprecate | getDeprecationFilter(): ?string | setDeprecationFilter(?string deprecationFilter): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewBackfillBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;

$newBackfill = NewBackfillBuilder::init(
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->replaceExistingEvents(true)
    ->closeTime(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->customerId('customer_id4')
    ->externalCustomerId('external_customer_id2')
    ->deprecationFilter('my_numeric_property > 100 AND my_other_property = \'bar\'')
    ->build();
```

