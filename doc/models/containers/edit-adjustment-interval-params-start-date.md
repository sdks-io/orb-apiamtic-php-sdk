
# Edit Adjustment Interval Params Start Date

## Data Type

`DateTime|string(StartOfTerm)|string(EndOfTerm)`

## Cases

| Type |
|  --- |
| `DateTime` |
| `DateTime` |
| [`string(StartOfTerm)`](../../../doc/models/start-of-term.md) |
| [`string(EndOfTerm)`](../../../doc/models/end-of-term.md) |

## DateTime

### Initialization Code

#### Example

```php
$value = DateTimeHelper::fromSimpleDateRequired('2016-03-13');
```

## DateTime

### Initialization Code

#### Example

```php
$value = DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z');
```

## string(StartOfTerm)

### Initialization Code

#### Example

```php
$value = StartOfTerm::START_OF_TERM;
```

## string(EndOfTerm)

### Initialization Code

#### Example

```php
$value = EndOfTerm::END_OF_TERM;
```

