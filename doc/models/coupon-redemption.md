
# Coupon Redemption

*This model accepts additional fields of type array.*

## Structure

`CouponRedemption`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `couponId` | `string` | Required | - | getCouponId(): string | setCouponId(string couponId): void |
| `startDate` | `DateTime` | Required | - | getStartDate(): \DateTime | setStartDate(\DateTime startDate): void |
| `endDate` | `?DateTime` | Required | - | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CouponRedemptionBuilder;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\ApiHelper;

$couponRedemption = CouponRedemptionBuilder::init(
    'coupon_id2',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->endDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

