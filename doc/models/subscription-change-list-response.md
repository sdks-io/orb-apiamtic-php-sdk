
# Subscription Change List Response

*This model accepts additional fields of type array.*

## Structure

`SubscriptionChangeListResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `status` | [`string(Status12)`](../../doc/models/status-12.md) | Required | - | getStatus(): string | setStatus(string status): void |
| `appliedAt` | `?DateTime` | Optional | When this change was applied. | getAppliedAt(): ?\DateTime | setAppliedAt(?\DateTime appliedAt): void |
| `cancelledAt` | `?DateTime` | Optional | When this change was cancelled. | getCancelledAt(): ?\DateTime | setCancelledAt(?\DateTime cancelledAt): void |
| `expirationTime` | `DateTime` | Required | Subscription change will be cancelled at this time and can no longer be applied. | getExpirationTime(): \DateTime | setExpirationTime(\DateTime expirationTime): void |
| `subscriptionId` | `?string` | Required | - | getSubscriptionId(): ?string | setSubscriptionId(?string subscriptionId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\SubscriptionChangeListResponseBuilder;
use ApiReferenceLib\Models\Status12;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$subscriptionChangeListResponse = SubscriptionChangeListResponseBuilder::init(
    'id6',
    Status12::APPLIED,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->appliedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->cancelledAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->subscriptionId('subscription_id6')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

