
# New Coupon

## Structure

`NewCoupon`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `redemptionCode` | `string` | Required | This string can be used to redeem this coupon for a given subscription. | getRedemptionCode(): string | setRedemptionCode(string redemptionCode): void |
| `discount` | NewCoupon[PercentageDiscount](../../doc/models/percentage-discount.md)\|NewCoupon[AmountDiscount](../../doc/models/amount-discount.md) | Required | This is a container for one-of cases. | getDiscount(): | setDiscount( discount): void |
| `durationInMonths` | `?int` | Optional | This allows for a coupon's discount to apply for a limited time (determined in months); a `null` value here means "unlimited time".<br><br>**Constraints**: `>= 1`, `<= 120` | getDurationInMonths(): ?int | setDurationInMonths(?int durationInMonths): void |
| `maxRedemptions` | `?int` | Optional | The maximum number of redemptions allowed for this coupon before it is exhausted;`null` here means "unlimited".<br><br>**Constraints**: `>= 1`, `<= 1000000000` | getMaxRedemptions(): ?int | setMaxRedemptions(?int maxRedemptions): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewCouponBuilder;
use ApiReferenceLib\Models\Builders\NewCouponPercentageDiscountBuilder;
use ApiReferenceLib\ApiHelper;

$newCoupon = NewCouponBuilder::init(
    'HALFOFF',
    NewCouponPercentageDiscountBuilder::init(
        1.38
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build()
)
    ->durationInMonths(12)
    ->maxRedemptions(214)
    ->build();
```

