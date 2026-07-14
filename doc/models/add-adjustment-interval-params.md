
# Add Adjustment Interval Params

*This model accepts additional fields of type array.*

## Structure

`AddAdjustmentIntervalParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `adjustmentId` | `?string` | Optional | The ID of the adjustment to add to the subscription. Adjustment IDs can be re-used from existing subscriptions or plans, but adjustments associated with coupon redemptions cannot be re-used. | getAdjustmentId(): ?string | setAdjustmentId(?string adjustmentId): void |
| `adjustment` | `?array` | Optional | The definition of a new adjustment to create and add to the subscription. | getAdjustment(): ?array | setAdjustment(?array adjustment): void |
| `startDate` | DateTime\|string([StartOfTerm](../../doc/models/start-of-term.md))\|string([EndOfTerm](../../doc/models/end-of-term.md)) | Required | This is a container for one-of cases. | getStartDate(): | setStartDate( startDate): void |
| `endDate` | DateTime\|string([StartOfTerm](../../doc/models/start-of-term.md))\|string([EndOfTerm](../../doc/models/end-of-term.md))\|null | Optional | This is a container for one-of cases. | getEndDate(): | setEndDate( endDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AddAdjustmentIntervalParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$addAdjustmentIntervalParams = AddAdjustmentIntervalParamsBuilder::init(
    DateTimeHelper::fromSimpleDateRequired('2023-05-01')
)
    ->adjustmentId('h74gfhdjvn7ujokd')
    ->adjustment(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->endDate(
        DateTimeHelper::fromSimpleDateRequired('2023-07-10')
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

