
# Coupon Discount

## Data Type

`PercentageDiscount|AmountDiscount`

## Cases

| Type |
|  --- |
| [`PercentageDiscount`](../../../doc/models/percentage-discount.md) |
| [`AmountDiscount`](../../../doc/models/amount-discount.md) |

## PercentageDiscount

### Initialization Code

#### Example

```php
$value = PercentageDiscountBuilder::init(
    0.15
)
    ->appliesToPriceIds(
        [
            'h74gfhdjvn7ujokd',
            '7hfgtgjnbvc3ujkl'
        ]
    )
    ->build();
```

## AmountDiscount

### Initialization Code

#### Example

```php
$value = AmountDiscountBuilder::init(
    'amount_discount8'
)
    ->appliesToPriceIds(
        [
            'h74gfhdjvn7ujokd',
            '7hfgtgjnbvc3ujkl'
        ]
    )
    ->build();
```

