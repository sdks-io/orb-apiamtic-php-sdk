
# Update Trial Request Params

## Structure

`UpdateTrialRequestParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `trialEndDate` | DateTime\|string([TrialEndDate](../../doc/models/trial-end-date.md)) | Required | This is a container for one-of cases. | getTrialEndDate(): | setTrialEndDate( trialEndDate): void |
| `shift` | `?bool` | Optional | If true, shifts subsequent price and adjustment intervals (preserving their durations, but adjusting their absolute dates).<br><br>**Default**: `false` | getShift(): ?bool | setShift(?bool shift): void |

## Example

```php
use ApiReferenceLib\Models\Builders\UpdateTrialRequestParamsBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;

$updateTrialRequestParams = UpdateTrialRequestParamsBuilder::init(
    DateTimeHelper::fromRfc3339DateTimeRequired('2017-07-21T17:32:28Z')
)
    ->shift(false)
    ->build();
```

