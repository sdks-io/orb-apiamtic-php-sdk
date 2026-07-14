
# Subscription Usage

## Data Type

`UngroupedSubscriptionUsage|GroupedSubscriptionUsage`

## Cases

| Type |
|  --- |
| [`UngroupedSubscriptionUsage`](../../../doc/models/ungrouped-subscription-usage.md) |
| [`GroupedSubscriptionUsage`](../../../doc/models/grouped-subscription-usage.md) |

## UngroupedSubscriptionUsage

### Initialization Code

#### Example

```php
$value = UngroupedSubscriptionUsageBuilder::init(
    [
        UngroupedSubscriptionUsageRecordBuilder::init(
            [
                UsageBuilder::init(
                    162.34,
                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                )->build()
            ],
            BillableMetricSimpleBuilder::init(
                'id8',
                'name8'
            )->build(),
            ViewMode::PERIODIC
        )->build()
    ]
)->build();
```

## GroupedSubscriptionUsage

### Initialization Code

#### Example

```php
$value = GroupedSubscriptionUsageBuilder::init(
    [
        GroupedSubscriptionUsageRecordBuilder::init(
            [
                UsageBuilder::init(
                    162.34,
                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                )->build()
            ],
            BillableMetricSimpleBuilder::init(
                'id8',
                'name8'
            )->build(),
            MetricGroupBuilder::init(
                'property_key2',
                'property_value6'
            )->build(),
            ViewMode::PERIODIC
        )->build()
    ]
)->build();
```

