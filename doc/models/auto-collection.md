
# Auto Collection

*This model accepts additional fields of type array.*

## Structure

`AutoCollection`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `nextAttemptAt` | `?DateTime` | Required | If the invoice is scheduled for auto-collection, this field will reflect when the next attempt will occur. If dunning has been exhausted, or auto-collection is not enabled for this invoice, this field will be `null`. | getNextAttemptAt(): ?\DateTime | setNextAttemptAt(?\DateTime nextAttemptAt): void |
| `previouslyAttemptedAt` | `?DateTime` | Required | If Orb has ever attempted payment auto-collection for this invoice, this field will reflect when that attempt occurred. In conjunction with `next_attempt_at`, this can be used to tell whether the invoice is currently in dunning (that is, `previously_attempted_at` is non-null, and `next_attempt_time` is non-null), or if dunning has been exhausted (`previously_attempted_at` is non-null, but `next_attempt_time` is null). | getPreviouslyAttemptedAt(): ?\DateTime | setPreviouslyAttemptedAt(?\DateTime previouslyAttemptedAt): void |
| `enabled` | `?bool` | Required | True only if auto-collection is enabled for this invoice. | getEnabled(): ?bool | setEnabled(?bool enabled): void |
| `numAttempts` | `?int` | Required | Number of auto-collection payment attempts. | getNumAttempts(): ?int | setNumAttempts(?int numAttempts): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AutoCollectionBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$autoCollection = AutoCollectionBuilder::init()
    ->nextAttemptAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->previouslyAttemptedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->enabled(false)
    ->numAttempts(218)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

