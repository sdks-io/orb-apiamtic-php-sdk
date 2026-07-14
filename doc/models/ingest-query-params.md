
# Ingest Query Params

## Structure

`IngestQueryParams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `debug` | `?bool` | Optional | Pending Deprecation: Flag to enable additional debug information in the endpoint response<br><br>**Default**: `false` | getDebug(): ?bool | setDebug(?bool debug): void |
| `backfillId` | `?string` | Optional | If this ingestion request is part of a backfill, this parameter ties the ingested events to the backfill | getBackfillId(): ?string | setBackfillId(?string backfillId): void |

## Example

```php
use ApiReferenceLib\Models\Builders\IngestQueryParamsBuilder;

$ingestQueryParams = IngestQueryParamsBuilder::init()
    ->debug(false)
    ->backfillId('backfill_id8')
    ->build();
```

