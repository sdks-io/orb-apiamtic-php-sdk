
# Credit Ledger Entry

The [Credit Ledger Entry resource](/product-catalog/prepurchase) models prepaid credits within Orb.

## Data Type

`IncrementLedgerEntry|DecrementLedgerEntry|ExpirationChangeLedgerEntry|CreditBlockExpiryLedgerEntry|VoidLedgerEntry|VoidInitiatedLedgerEntry|AmendmentLedgerEntry`

## Cases

| Type |
|  --- |
| [`IncrementLedgerEntry`](../../../doc/models/increment-ledger-entry.md) |
| [`DecrementLedgerEntry`](../../../doc/models/decrement-ledger-entry.md) |
| [`ExpirationChangeLedgerEntry`](../../../doc/models/expiration-change-ledger-entry.md) |
| [`CreditBlockExpiryLedgerEntry`](../../../doc/models/credit-block-expiry-ledger-entry.md) |
| [`VoidLedgerEntry`](../../../doc/models/void-ledger-entry.md) |
| [`VoidInitiatedLedgerEntry`](../../../doc/models/void-initiated-ledger-entry.md) |
| [`AmendmentLedgerEntry`](../../../doc/models/amendment-ledger-entry.md) |

## IncrementLedgerEntry

### Initialization Code

#### Example

```php
$value = IncrementLedgerEntryBuilder::init(
    [
        'key0' => 'metadata7',
        'key1' => 'metadata6',
        'key2' => 'metadata5'
    ],
    'id0',
    222,
    EntryStatus::COMMITTED,
    CustomerMinifiedBuilder::init(
        'id0'
    )
        ->externalCustomerId('external_customer_id6')
        ->build(),
    251.72,
    52.02,
    53.52,
    'currency0',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    AffectedBlockBuilder::init(
        'id0',
        [
            PriceFilterBuilder::init(
                Field::PRICING_UNIT_ID,
                Operator::INCLUDES,
                [
                    'values0',
                    'values9'
                ]
            )->build()
        ]
    )
        ->expiryDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
        ->perUnitCostBasis('per_unit_cost_basis0')
        ->build()
)
    ->description('description0')
    ->build();
```

## DecrementLedgerEntry

### Initialization Code

#### Example

```php
$value = DecrementLedgerEntryBuilder::init(
    [
        'key0' => 'metadata7',
        'key1' => 'metadata6',
        'key2' => 'metadata5'
    ],
    'id0',
    206,
    EntryStatus::COMMITTED,
    CustomerMinifiedBuilder::init(
        'id0'
    )
        ->externalCustomerId('external_customer_id6')
        ->build(),
    228.52,
    28.82,
    30.32,
    'currency0',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    AffectedBlockBuilder::init(
        'id0',
        [
            PriceFilterBuilder::init(
                Field::PRICING_UNIT_ID,
                Operator::INCLUDES,
                [
                    'values0',
                    'values9'
                ]
            )->build()
        ]
    )
        ->expiryDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
        ->perUnitCostBasis('per_unit_cost_basis0')
        ->build()
)
    ->description('description0')
    ->build();
```

## ExpirationChangeLedgerEntry

### Initialization Code

#### Example

```php
$value = ExpirationChangeLedgerEntryBuilder::init(
    [
        'key0' => 'metadata7'
    ],
    'id0',
    238,
    EntryStatus::COMMITTED,
    CustomerMinifiedBuilder::init(
        'id0'
    )
        ->externalCustomerId('external_customer_id6')
        ->build(),
    6.12,
    62.42,
    63.92,
    'currency0',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    AffectedBlockBuilder::init(
        'id0',
        [
            PriceFilterBuilder::init(
                Field::PRICING_UNIT_ID,
                Operator::INCLUDES,
                [
                    'values0',
                    'values9'
                ]
            )->build()
        ]
    )
        ->expiryDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
        ->perUnitCostBasis('per_unit_cost_basis0')
        ->build()
)
    ->description('description0')
    ->newBlockExpiryDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->build();
```

## CreditBlockExpiryLedgerEntry

### Initialization Code

#### Example

```php
$value = CreditBlockExpiryLedgerEntryBuilder::init(
    [
        'key0' => 'metadata5',
        'key1' => 'metadata6'
    ],
    'id8',
    136,
    EntryStatus::COMMITTED,
    CustomerMinifiedBuilder::init(
        'id0'
    )
        ->externalCustomerId('external_customer_id6')
        ->build(),
    84.3,
    140.6,
    142.1,
    'currency8',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    AffectedBlockBuilder::init(
        'id0',
        [
            PriceFilterBuilder::init(
                Field::PRICING_UNIT_ID,
                Operator::INCLUDES,
                [
                    'values0',
                    'values9'
                ]
            )->build()
        ]
    )
        ->expiryDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
        ->perUnitCostBasis('per_unit_cost_basis0')
        ->build()
)
    ->description('description8')
    ->build();
```

## VoidLedgerEntry

### Initialization Code

#### Example

```php
$value = VoidLedgerEntryBuilder::init(
    [
        'key0' => 'metadata9'
    ],
    'id2',
    10,
    EntryStatus::COMMITTED,
    CustomerMinifiedBuilder::init(
        'id0'
    )
        ->externalCustomerId('external_customer_id6')
        ->build(),
    119.04,
    175.34,
    176.84,
    'currency2',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    AffectedBlockBuilder::init(
        'id0',
        [
            PriceFilterBuilder::init(
                Field::PRICING_UNIT_ID,
                Operator::INCLUDES,
                [
                    'values0',
                    'values9'
                ]
            )->build()
        ]
    )
        ->expiryDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
        ->perUnitCostBasis('per_unit_cost_basis0')
        ->build(),
    252.66
)
    ->description('description2')
    ->voidReason('void_reason8')
    ->build();
```

## VoidInitiatedLedgerEntry

### Initialization Code

#### Example

```php
$value = VoidInitiatedLedgerEntryBuilder::init(
    [
        'key0' => 'metadata7',
        'key1' => 'metadata8',
        'key2' => 'metadata9'
    ],
    'id6',
    84,
    EntryStatus::COMMITTED,
    CustomerMinifiedBuilder::init(
        'id0'
    )
        ->externalCustomerId('external_customer_id6')
        ->build(),
    104.62,
    48.32,
    46.82,
    'currency4',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    AffectedBlockBuilder::init(
        'id0',
        [
            PriceFilterBuilder::init(
                Field::PRICING_UNIT_ID,
                Operator::INCLUDES,
                [
                    'values0',
                    'values9'
                ]
            )->build()
        ]
    )
        ->expiryDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
        ->perUnitCostBasis('per_unit_cost_basis0')
        ->build(),
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    29
)
    ->description('description4')
    ->voidReason('void_reason8')
    ->build();
```

## AmendmentLedgerEntry

### Initialization Code

#### Example

```php
$value = AmendmentLedgerEntryBuilder::init(
    [
        'key0' => 'metadata3',
        'key1' => 'metadata2',
        'key2' => 'metadata1'
    ],
    'id6',
    200,
    EntryStatus::COMMITTED,
    CustomerMinifiedBuilder::init(
        'id0'
    )
        ->externalCustomerId('external_customer_id6')
        ->build(),
    143.98,
    200.28,
    201.78,
    'currency6',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    AffectedBlockBuilder::init(
        'id0',
        [
            PriceFilterBuilder::init(
                Field::PRICING_UNIT_ID,
                Operator::INCLUDES,
                [
                    'values0',
                    'values9'
                ]
            )->build()
        ]
    )
        ->expiryDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
        ->perUnitCostBasis('per_unit_cost_basis0')
        ->build()
)
    ->description('description6')
    ->build();
```

