
# Plan Minified with Version

*This model accepts additional fields of type array.*

## Structure

`PlanMinifiedWithVersion`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?string` | Required | - | getId(): ?string | setId(?string id): void |
| `externalPlanId` | `?string` | Required | An optional user-defined ID for this plan resource, used throughout the system as an alias for this Plan. Use this field to identify a plan by an existing identifier in your system. | getExternalPlanId(): ?string | setExternalPlanId(?string externalPlanId): void |
| `name` | `?string` | Required | - | getName(): ?string | setName(?string name): void |
| `planVersion` | `string` | Required | - | getPlanVersion(): string | setPlanVersion(string planVersion): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PlanMinifiedWithVersionBuilder;
use ApiReferenceLib\ApiHelper;

$planMinifiedWithVersion = PlanMinifiedWithVersionBuilder::init(
    'plan_version2'
)
    ->id('m2t5akQeh2obwxeU')
    ->externalPlanId('m2t5akQeh2obwxeU')
    ->name('Example plan')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

