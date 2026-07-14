
# Ingest Event Idempotency Key Only

*This model accepts additional fields of type array.*

## Structure

`IngestEventIdempotencyKeyOnly`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `idempotencyKey` | `string` | Required | - | getIdempotencyKey(): string | setIdempotencyKey(string idempotencyKey): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use ApiReferenceLib\Models\Builders\IngestEventIdempotencyKeyOnlyBuilder;
use ApiReferenceLib\ApiHelper;

$ingestEventIdempotencyKeyOnly = IngestEventIdempotencyKeyOnlyBuilder::init(
    'idempotency_key2'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

