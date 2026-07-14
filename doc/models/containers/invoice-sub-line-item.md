
# Invoice Sub Line Item

## Data Type

`MatrixSubLineItem|TierSubLineItem|OtherSubLineItem`

## Cases

| Type |
|  --- |
| [`MatrixSubLineItem`](../../../doc/models/matrix-sub-line-item.md) |
| [`TierSubLineItem`](../../../doc/models/tier-sub-line-item.md) |
| [`OtherSubLineItem`](../../../doc/models/other-sub-line-item.md) |

## MatrixSubLineItem

### Initialization Code

#### Example

```php
$value = MatrixSubLineItemBuilder::init(
    '9.00',
    'Tier One',
    5,
    SubLineItemMatrixConfigBuilder::init(
        [
            'dimension_values0'
        ]
    )->build()
)
    ->grouping(
        SubLineItemGroupingBuilder::init(
            'region'
        )
            ->value('west')
            ->build()
    )
    ->build();
```

## TierSubLineItem

### Initialization Code

#### Example

```php
$value = TierSubLineItemBuilder::init(
    '9.00',
    'Tier One',
    5,
    TierSubLineItemTierConfigBuilder::init(
        1,
        '3.00'
    )
        ->lastUnit(1000)
        ->build()
)
    ->grouping(
        SubLineItemGroupingBuilder::init(
            'region'
        )
            ->value('west')
            ->build()
    )
    ->build();
```

## OtherSubLineItem

### Initialization Code

#### Example

```php
$value = OtherSubLineItemBuilder::init(
    '9.00',
    'Tier One',
    5
)
    ->grouping(
        SubLineItemGroupingBuilder::init(
            'region'
        )
            ->value('west')
            ->build()
    )
    ->build();
```

