
# Plan Phase

*This model accepts additional fields of type array.*

## Structure

`PlanPhase`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `description` | `?string` | Required | - | getDescription(): ?string | setDescription(?string description): void |
| `duration` | `?int` | Required | How many terms of length `duration_unit` this phase is active for. If null, this phase is evergreen and active indefinitely | getDuration(): ?int | setDuration(?int duration): void |
| `durationUnit` | [`?string(DurationUnit3)`](../../doc/models/duration-unit-3.md) | Required | - | getDurationUnit(): ?string | setDurationUnit(?string durationUnit): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `order` | `int` | Required | Determines the ordering of the phase in a plan's lifecycle. 1 = first phase. | getOrder(): int | setOrder(int order): void |
| `minimum` | [`?Minimum`](../../doc/models/minimum.md) | Required | - | getMinimum(): ?Minimum | setMinimum(?Minimum minimum): void |
| `maximum` | [`?Maximum`](../../doc/models/maximum.md) | Required | - | getMaximum(): ?Maximum | setMaximum(?Maximum maximum): void |
| `maximumAmount` | `?string` | Required | - | getMaximumAmount(): ?string | setMaximumAmount(?string maximumAmount): void |
| `minimumAmount` | `?string` | Required | - | getMinimumAmount(): ?string | setMinimumAmount(?string minimumAmount): void |
| `discount` | `?array` | Required | - | getDiscount(): ?array | setDiscount(?array discount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\PlanPhaseBuilder;
use ApiReferenceLib\Models\DurationUnit3;
use ApiReferenceLib\Models\Builders\MinimumBuilder;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\MaximumBuilder;

$planPhase = PlanPhaseBuilder::init(
    'id0',
    'name0',
    244
)
    ->description('description0')
    ->duration(156)
    ->durationUnit(DurationUnit3::MONTHLY)
    ->minimum(
        MinimumBuilder::init(
            'minimum_amount4',
            [
                PriceFilterBuilder::init(
                    Field::PRICING_UNIT_ID,
                    Operator::INCLUDES,
                    [
                        'values0',
                        'values9'
                    ]
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            ],
            [
                'applies_to_price_ids4',
                'applies_to_price_ids5',
                'applies_to_price_ids6'
            ]
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->maximum(
        MaximumBuilder::init(
            'maximum_amount4',
            [
                PriceFilterBuilder::init(
                    Field::PRICING_UNIT_ID,
                    Operator::INCLUDES,
                    [
                        'values0',
                        'values9'
                    ]
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            ],
            [
                'applies_to_price_ids6',
                'applies_to_price_ids7',
                'applies_to_price_ids8'
            ]
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->maximumAmount('maximum_amount4')
    ->minimumAmount('minimum_amount2')
    ->discount(ApiHelper::deserialize('{"discount_type":"percentage","applies_to_price_ids":["h74gfhdjvn7ujokd","7hfgtgjnbvc3ujkl"],"percentage_discount":0.15}'))
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

