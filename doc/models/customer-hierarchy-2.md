
# Customer Hierarchy 2

The hierarchical relationships for this customer.

*This model accepts additional fields of type array.*

## Structure

`CustomerHierarchy2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `parent` | [`?CustomerMinified`](../../doc/models/customer-minified.md) | Required | - | getParent(): ?CustomerMinified | setParent(?CustomerMinified parent): void |
| `children` | [`CustomerMinified[]`](../../doc/models/customer-minified.md) | Required | - | getChildren(): array | setChildren(array children): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CustomerHierarchy2Builder;
use ApiReferenceLib\Models\Builders\CustomerMinifiedBuilder;
use ApiReferenceLib\ApiHelper;

$customerHierarchy2 = CustomerHierarchy2Builder::init(
    [
        CustomerMinifiedBuilder::init(
            'id8'
        )
            ->externalCustomerId('external_customer_id4')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->parent(
        CustomerMinifiedBuilder::init(
            'id0'
        )
            ->externalCustomerId('external_customer_id6')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

