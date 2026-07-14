
# Plan Version Change Effective Time

## Data Type

`DateTime|string(EffectiveTime)`

## Cases

| Type |
|  --- |
| `DateTime` |
| `DateTime` |
| [`string(EffectiveTime)`](../../../doc/models/effective-time.md) |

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

## string(EffectiveTime)

### Initialization Code

#### Example

```php
$value = EffectiveTime::END_OF_TERM;
```

