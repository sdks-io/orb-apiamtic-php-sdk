
# Filter Rule

Configuration for a single property filter

## Structure

`FilterRule`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `propertyKey` | `string` | Required | Event property key to filter on<br><br>**Constraints**: *Minimum Length*: `1` | getPropertyKey(): string | setPropertyKey(string propertyKey): void |
| `propertyValue` | `string` | Required | Event property value to match<br><br>**Constraints**: *Minimum Length*: `1` | getPropertyValue(): string | setPropertyValue(string propertyValue): void |

## Example

```php
use ApiReferenceLib\Models\Builders\FilterRuleBuilder;

$filterRule = FilterRuleBuilder::init(
    'property_key8',
    'property_value2'
)->build();
```

