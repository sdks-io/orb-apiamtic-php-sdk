
# Amount Discount Creation Params

*This model accepts additional fields of type array.*

## Structure

`AmountDiscountCreationParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `discountType` | `string` | Required, Constant | **Value**: `'amount'` | getDiscountType(): string | setDiscountType(string discountType): void |
| `amountDiscount` | `float` | Required | Only available if discount_type is `amount`.<br><br>**Constraints**: `>= 0` | getAmountDiscount(): float | setAmountDiscount(float amountDiscount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\AmountDiscountCreationParamsBuilder;
use ApiReferenceLib\ApiHelper;

$amountDiscountCreationParams = AmountDiscountCreationParamsBuilder::init(
    10
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

