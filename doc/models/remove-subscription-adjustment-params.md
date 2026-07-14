
# Remove Subscription Adjustment Params

*This model accepts additional fields of type array.*

## Structure

`RemoveSubscriptionAdjustmentParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `adjustmentId` | `string` | Required | The id of the adjustment to remove on the subscription. | getAdjustmentId(): string | setAdjustmentId(string adjustmentId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\RemoveSubscriptionAdjustmentParamsBuilder;
use ApiReferenceLib\ApiHelper;

$removeSubscriptionAdjustmentParams = RemoveSubscriptionAdjustmentParamsBuilder::init(
    'h74gfhdjvn7ujokd'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

