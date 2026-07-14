
# New License Allocation

*This model accepts additional fields of type array.*

## Structure

`NewLicenseAllocation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `currency` | `string` | Required | The currency of the license allocation. | getCurrency(): string | setCurrency(string currency): void |
| `amount` | `string` | Required | The amount of credits granted per active license per cadence. | getAmount(): string | setAmount(string amount): void |
| `writeOffOverage` | `?bool` | Optional | When True, overage beyond the allocation is written off. | getWriteOffOverage(): ?bool | setWriteOffOverage(?bool writeOffOverage): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\NewLicenseAllocationBuilder;
use ApiReferenceLib\ApiHelper;

$newLicenseAllocation = NewLicenseAllocationBuilder::init(
    'currency4',
    'amount6'
)
    ->writeOffOverage(false)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

