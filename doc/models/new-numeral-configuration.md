
# New Numeral Configuration

*This model accepts additional fields of type array.*

## Structure

`NewNumeralConfiguration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `taxExempt` | `bool` | Required | - | getTaxExempt(): bool | setTaxExempt(bool taxExempt): void |
| `automaticTaxEnabled` | `?bool` | Optional | Whether to automatically calculate tax for this customer. When null, inherits from account-level setting. When true or false, overrides the account setting. | getAutomaticTaxEnabled(): ?bool | setAutomaticTaxEnabled(?bool automaticTaxEnabled): void |
| `taxProvider` | `string` | Required, Constant | **Value**: `'numeral'` | getTaxProvider(): string | setTaxProvider(string taxProvider): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewNumeralConfigurationBuilder;
use ApiReferenceLib\ApiHelper;

$newNumeralConfiguration = NewNumeralConfigurationBuilder::init(
    false
)
    ->automaticTaxEnabled(false)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

