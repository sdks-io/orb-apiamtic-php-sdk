
# Preview Event

## Structure

`PreviewEvent`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `customerId` | `?string` | Optional | The Orb Customer identifier | getCustomerId(): ?string | setCustomerId(?string customerId): void |
| `externalCustomerId` | `?string` | Optional | An alias for the Orb customer, whose mapping is specified when creating the customer | getExternalCustomerId(): ?string | setExternalCustomerId(?string externalCustomerId): void |
| `eventName` | `string` | Required | A name to meaningfully identify the action or event type. | getEventName(): string | setEventName(string eventName): void |
| `timestamp` | `DateTime` | Required | An ISO 8601 format date with no timezone offset (i.e. UTC). This should represent the time that usage was recorded, and is particularly important to attribute usage to a given billing period. | getTimestamp(): \DateTime | setTimestamp(\DateTime timestamp): void |
| `properties` | `array` | Required | A dictionary of custom properties. Values in this dictionary must be numeric, boolean, or strings. Nested dictionaries are disallowed. | getProperties(): array | setProperties(array properties): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PreviewEventBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$previewEvent = PreviewEventBuilder::init(
    'event_name0',
    DateTimeHelper::fromRfc3339DateTimeRequired('2020-12-09T16:09:53Z'),
    ApiHelper::deserialize('{"key1":"val1","key2":"val2"}')
)
    ->customerId('customer_id6')
    ->externalCustomerId('external_customer_id4')
    ->build();
```

