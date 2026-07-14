
# Replace Subscription Adjustment Params Adjustment

## Data Type

`NewPercentageDiscount|NewUsageDiscount|NewAmountDiscount|NewMinimum|NewMaximum|NewTieredPercentageDiscount`

## Cases

| Type |
|  --- |
| [`NewPercentageDiscount`](../../../doc/models/new-percentage-discount.md) |
| [`NewUsageDiscount`](../../../doc/models/new-usage-discount.md) |
| [`NewAmountDiscount`](../../../doc/models/new-amount-discount.md) |
| [`NewMinimum`](../../../doc/models/new-minimum.md) |
| [`NewMaximum`](../../../doc/models/new-maximum.md) |
| [`NewTieredPercentageDiscount`](../../../doc/models/new-tiered-percentage-discount.md) |

## NewPercentageDiscount

### Initialization Code

#### Example

```php
$value = NewPercentageDiscountBuilder::init(
    176.02
)
    ->appliesToPriceIds(
        [
            'price_1',
            'price_2'
        ]
    )
    ->appliesToItemIds(
        [
            'item_1',
            'item_2'
        ]
    )
    ->currency('[
  "USD",
  "JPY",
  "credits"
]')
    ->isInvoiceLevel(true)
    ->build();
```

## NewUsageDiscount

### Initialization Code

#### Example

```php
$value = NewUsageDiscountBuilder::init(
    137.88
)
    ->appliesToPriceIds(
        [
            'price_1',
            'price_2'
        ]
    )
    ->appliesToItemIds(
        [
            'item_1',
            'item_2'
        ]
    )
    ->currency('[
  "USD",
  "JPY",
  "credits"
]')
    ->isInvoiceLevel(true)
    ->build();
```

## NewAmountDiscount

### Initialization Code

#### Example

```php
$value = NewAmountDiscountBuilder::init(
    'amount_discount4'
)
    ->appliesToPriceIds(
        [
            'price_1',
            'price_2'
        ]
    )
    ->appliesToItemIds(
        [
            'item_1',
            'item_2'
        ]
    )
    ->currency('[
  "USD",
  "JPY",
  "credits"
]')
    ->isInvoiceLevel(true)
    ->build();
```

## NewMinimum

### Initialization Code

#### Example

```php
$value = NewMinimumBuilder::init(
    'minimum_amount6',
    'item_id6'
)
    ->appliesToPriceIds(
        [
            'price_1',
            'price_2'
        ]
    )
    ->appliesToItemIds(
        [
            'item_1',
            'item_2'
        ]
    )
    ->currency('[
  "USD",
  "JPY",
  "credits"
]')
    ->isInvoiceLevel(true)
    ->build();
```

## NewMaximum

### Initialization Code

#### Example

```php
$value = NewMaximumBuilder::init(
    'maximum_amount4'
)
    ->appliesToPriceIds(
        [
            'price_1',
            'price_2'
        ]
    )
    ->appliesToItemIds(
        [
            'item_1',
            'item_2'
        ]
    )
    ->currency('[
  "USD",
  "JPY",
  "credits"
]')
    ->isInvoiceLevel(true)
    ->build();
```

## NewTieredPercentageDiscount

### Initialization Code

#### Example

```php
$value = NewTieredPercentageDiscountBuilder::init(
    [
        NewTieredPercentageDiscountTierBuilder::init(
            126.76,
            64.16
        )->build()
    ]
)
    ->appliesToPriceIds(
        [
            'price_1',
            'price_2'
        ]
    )
    ->appliesToItemIds(
        [
            'item_1',
            'item_2'
        ]
    )
    ->currency('[
  "USD",
  "JPY",
  "credits"
]')
    ->isInvoiceLevel(true)
    ->build();
```

