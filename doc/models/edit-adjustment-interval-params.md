
# Edit Adjustment Interval Params

*This model accepts additional fields of type array.*

## Structure

`EditAdjustmentIntervalParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `adjustmentIntervalId` | `string` | Required | The id of the adjustment interval to edit. | getAdjustmentIntervalId(): string | setAdjustmentIntervalId(string adjustmentIntervalId): void |
| `startDate` | DateTime\|string([StartOfTerm](../../doc/models/start-of-term.md))\|string([EndOfTerm](../../doc/models/end-of-term.md))\|null | Optional | This is a container for one-of cases. | getStartDate(): | setStartDate( startDate): void |
| `endDate` | DateTime\|string([StartOfTerm](../../doc/models/start-of-term.md))\|string([EndOfTerm](../../doc/models/end-of-term.md))\|null | Optional | This is a container for one-of cases. | getEndDate(): | setEndDate( endDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\EditAdjustmentIntervalParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$editAdjustmentIntervalParams = EditAdjustmentIntervalParamsBuilder::init(
    'sdfs6wdjvn7ujokd'
)
    ->startDate(
        DateTimeHelper::fromSimpleDateRequired('2023-05-01')
    )
    ->endDate(
        DateTimeHelper::fromSimpleDateRequired('2023-07-10')
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

