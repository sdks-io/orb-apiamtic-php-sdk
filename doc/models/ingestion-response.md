
# Ingestion Response

*This model accepts additional fields of type array.*

## Structure

`IngestionResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `debug` | [`?Debug`](../../doc/models/debug.md) | Optional | Optional debug information (only present when debug=true is passed to the endpoint). Contains ingested and duplicate event idempotency keys. | getDebug(): ?Debug | setDebug(?Debug debug): void |
| `validationFailed` | [`ValidationError[]`](../../doc/models/validation-error.md) | Required | Contains all failing validation events. In the case of a 200, this array will always be empty. This field will always be present. | getValidationFailed(): array | setValidationFailed(array validationFailed): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\IngestionResponseBuilder;
use ApiReferenceLib\Models\Builders\ValidationErrorBuilder;
use ApiReferenceLib\ApiHelper;
use ApiReferenceLib\Models\Builders\DebugBuilder;

$ingestionResponse = IngestionResponseBuilder::init(
    [
        ValidationErrorBuilder::init(
            'idempotency_key0',
            [
                'validation_errors0'
            ]
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->debug(
        DebugBuilder::init(
            [
                'duplicate6',
                'duplicate7'
            ],
            [
                'ingested3',
                'ingested4',
                'ingested5'
            ]
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

