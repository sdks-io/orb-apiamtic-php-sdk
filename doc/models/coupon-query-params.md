
# Coupon Query Params

## Structure

`CouponQueryParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `limit` | `?int` | Optional | The number of items to fetch. Defaults to 20.<br><br>**Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` | getLimit(): ?int | setLimit(?int limit): void |
| `cursor` | `?string` | Optional | Cursor for pagination. This can be populated by the `next_cursor` value returned from the initial request. | getCursor(): ?string | setCursor(?string cursor): void |
| `showArchived` | `?bool` | Optional | Show archived coupons as well (by default, this endpoint only returns active coupons). | getShowArchived(): ?bool | setShowArchived(?bool showArchived): void |
| `redemptionCode` | `?string` | Optional | Filter to coupons matching this redemption code. | getRedemptionCode(): ?string | setRedemptionCode(?string redemptionCode): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CouponQueryParamsBuilder;

$couponQueryParams = CouponQueryParamsBuilder::init()
    ->limit(20)
    ->cursor('cursor4')
    ->showArchived(false)
    ->redemptionCode('redemption_code2')
    ->build();
```

