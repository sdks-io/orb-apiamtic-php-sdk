
# Redeem Coupon Params

## Structure

`RedeemCouponParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `couponId` | `?string` | Optional | Coupon ID to be redeemed for this subscription. | getCouponId(): ?string | setCouponId(?string couponId): void |
| `couponRedemptionCode` | `?string` | Optional | Redemption code of the coupon to be redeemed for this subscription. | getCouponRedemptionCode(): ?string | setCouponRedemptionCode(?string couponRedemptionCode): void |
| `changeOption` | [`string(ChangeOption1)`](../../doc/models/change-option-1.md) | Required | - | getChangeOption(): string | setChangeOption(string changeOption): void |
| `changeDate` | `?DateTime` | Optional | The date that the coupon discount should take effect. This parameter can only be passed if the `change_option` is `requested_date`. | getChangeDate(): ?\DateTime | setChangeDate(?\DateTime changeDate): void |
| `allowInvoiceCreditOrVoid` | `?bool` | Optional | If false, this request will fail if it would void an issued invoice or create a credit note. Consider using this as a safety mechanism if you do not expect existing invoices to be changed.<br><br>**Default**: `true` | getAllowInvoiceCreditOrVoid(): ?bool | setAllowInvoiceCreditOrVoid(?bool allowInvoiceCreditOrVoid): void |

## Example

```php
use ApiReferenceLib\Models\Builders\RedeemCouponParamsBuilder;
use ApiReferenceLib\Models\ChangeOption1;
use ApiReferenceLib\Utils\DateTimeHelper;

$redeemCouponParams = RedeemCouponParamsBuilder::init(
    ChangeOption1::END_OF_SUBSCRIPTION_TERM
)
    ->couponId('coupon_id6')
    ->couponRedemptionCode('coupon_redemption_code6')
    ->changeDate(DateTimeHelper::fromRfc3339DateTime('2017-07-21T17:32:28Z'))
    ->allowInvoiceCreditOrVoid(true)
    ->build();
```

