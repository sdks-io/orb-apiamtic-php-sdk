
# Threshold Override Params

Per-group threshold override on a grouped cost alert.

- An empty `thresholds` list silences alerts for this group (never fires).
- A non-empty list fully replaces the default thresholds for this group.

*This model accepts additional fields of type array.*

## Structure

`ThresholdOverrideParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `groupValues` | `string[]` | Required | The values of the grouping keys that identify this group. The list length must match the alert's grouping_keys, and values appear in the same order as grouping_keys. | getGroupValues(): array | setGroupValues(array groupValues): void |
| `thresholds` | [`Threshold[]`](../../doc/models/threshold.md) | Required | The thresholds to apply to this group. An empty list silences alerts for this group. A non-empty list fully replaces the default thresholds for this group. | getThresholds(): array | setThresholds(array thresholds): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\ThresholdOverrideParamsBuilder;
use ApiReferenceLib\Models\Builders\ThresholdBuilder;
use ApiReferenceLib\ApiHelper;

$thresholdOverrideParams = ThresholdOverrideParamsBuilder::init(
    [
        'group_values5',
        'group_values6'
    ],
    [
        ThresholdBuilder::init(
            88.44
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

