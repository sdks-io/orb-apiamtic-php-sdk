
# Credit Note Discount Applies to Price

*This model accepts additional fields of type array.*

## Structure

`CreditNoteDiscountAppliesToPrice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CreditNoteDiscountAppliesToPriceBuilder;
use ApiReferenceLib\ApiHelper;

$creditNoteDiscountAppliesToPrice = CreditNoteDiscountAppliesToPriceBuilder::init(
    'id6',
    'name6'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

