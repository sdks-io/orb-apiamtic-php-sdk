
# Edit Plan

## Structure

`EditPlan`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `?array<string,string>` | Optional | User-specified key/value pairs for the resource. Individual keys can be removed by setting the value to `null`, and the entire metadata mapping can be cleared by setting `metadata` to `null`. | getMetadata(): ?array | setMetadata(?array metadata): void |
| `externalPlanId` | `?string` | Optional | An optional user-defined ID for this plan resource, used throughout the system as an alias for this Plan. Use this field to identify a plan by an existing identifier in your system. | getExternalPlanId(): ?string | setExternalPlanId(?string externalPlanId): void |
| `description` | `?string` | Optional | An optional user-defined description of the plan. | getDescription(): ?string | setDescription(?string description): void |

## Example

```php
use ApiReferenceLib\Models\Builders\EditPlanBuilder;

$editPlan = EditPlanBuilder::init()
    ->metadata(
        [
            'key0' => 'metadata3'
        ]
    )
    ->externalPlanId('external_plan_id0')
    ->description('description0')
    ->build();
```

