
# Usage Discount Creation Params

*This model accepts additional fields of type array.*

## Structure

`UsageDiscountCreationParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `discountType` | `string` | Required, Constant | **Value**: `'usage'` | getDiscountType(): string | setDiscountType(string discountType): void |
| `usageDiscount` | `float` | Required | Only available if discount_type is `usage`. Number of usage units that this discount is for.<br><br>**Constraints**: `>= 0` | getUsageDiscount(): float | setUsageDiscount(float usageDiscount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\UsageDiscountCreationParamsBuilder;
use ApiReferenceLib\ApiHelper;

$usageDiscountCreationParams = UsageDiscountCreationParamsBuilder::init(
    2
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

