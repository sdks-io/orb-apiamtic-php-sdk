
# Coupons

*This model accepts additional fields of type array.*

## Structure

`Coupons`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`Coupon[]`](../../doc/models/coupon.md) | Required | - | getData(): array | setData(array data): void |
| `paginationMetadata` | [`PaginationMetadata`](../../doc/models/pagination-metadata.md) | Required | - | getPaginationMetadata(): PaginationMetadata | setPaginationMetadata(PaginationMetadata paginationMetadata): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\CouponsBuilder;
use ApiReferenceLib\Models\Builders\CouponBuilder;
use ApiReferenceLib\Models\Builders\PercentageDiscountBuilder;
use ApiReferenceLib\Models\Builders\PriceFilterBuilder;
use ApiReferenceLib\Models\Field;
use ApiReferenceLib\Models\Operator;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Utils\DateTimeHelper;
use ApiReferenceLib\Models\Builders\PaginationMetadataBuilder;

$coupons = CouponsBuilder::init(
    [
        CouponBuilder::init(
            '7iz2yanVjQoBZhyH',
            'HALFOFF',
            PercentageDiscountBuilder::init(
                0.15
            )
                ->appliesToPriceIds(
                    [
                        'h74gfhdjvn7ujokd',
                        '7hfgtgjnbvc3ujkl'
                    ]
                )
                ->filters(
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
                            ->build(),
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
                    ]
                )
                ->reason('reason8')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            218
        )
            ->durationInMonths(12)
            ->maxRedemptions(0)
            ->archivedAt(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    PaginationMetadataBuilder::init(
        false
    )
        ->nextCursor('next_cursor2')
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build()
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

