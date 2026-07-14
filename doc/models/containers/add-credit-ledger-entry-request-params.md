
# Add Credit Ledger Entry Request Params

## Data Type

`AddIncrementCreditLedgerEntryRequestParams|AddDecrementCreditLedgerEntryRequestParams|AddExpirationChangeCreditLedgerEntryRequestParams|AddVoidCreditLedgerEntryRequestParams|AddAmendmentCreditLedgerEntryRequestParams`

## Cases

| Type |
|  --- |
| [`AddIncrementCreditLedgerEntryRequestParams`](../../../doc/models/add-increment-credit-ledger-entry-request-params.md) |
| [`AddDecrementCreditLedgerEntryRequestParams`](../../../doc/models/add-decrement-credit-ledger-entry-request-params.md) |
| [`AddExpirationChangeCreditLedgerEntryRequestParams`](../../../doc/models/add-expiration-change-credit-ledger-entry-request-params.md) |
| [`AddVoidCreditLedgerEntryRequestParams`](../../../doc/models/add-void-credit-ledger-entry-request-params.md) |
| [`AddAmendmentCreditLedgerEntryRequestParams`](../../../doc/models/add-amendment-credit-ledger-entry-request-params.md) |

## AddIncrementCreditLedgerEntryRequestParams

### Initialization Code

#### Example

```php
$value = AddIncrementCreditLedgerEntryRequestParamsBuilder::init(
    230.24
)->build();
```

## AddDecrementCreditLedgerEntryRequestParams

### Initialization Code

#### Example

```php
$value = AddDecrementCreditLedgerEntryRequestParamsBuilder::init(
    198.24
)->build();
```

## AddExpirationChangeCreditLedgerEntryRequestParams

### Initialization Code

#### Example

```php
$value = AddExpirationChangeCreditLedgerEntryRequestParamsBuilder::init(
    DateTimeHelper::fromSimpleDateRequired('2016-03-13')
)->build();
```

## AddVoidCreditLedgerEntryRequestParams

### Initialization Code

#### Example

```php
$value = AddVoidCreditLedgerEntryRequestParamsBuilder::init(
    'block_id6',
    7.9
)->build();
```

## AddAmendmentCreditLedgerEntryRequestParams

### Initialization Code

#### Example

```php
$value = AddAmendmentCreditLedgerEntryRequestParamsBuilder::init(
    79,
    'block_id6'
)->build();
```

