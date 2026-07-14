# Creditnote

```php
$creditnoteApi = $client->getCreditnoteApi();
```

## Class Name

`CreditnoteApi`

## Methods

* [List-Credit-Notes](../../doc/controllers/creditnote.md#list-credit-notes)
* [Create-Credit-Note](../../doc/controllers/creditnote.md#create-credit-note)
* [Fetch-Credit-Note](../../doc/controllers/creditnote.md#fetch-credit-note)


# List-Credit-Notes

Get a paginated list of CreditNotes. Users can also filter by
customer_id, subscription_id, or external_customer_id. The credit notes will be returned
in reverse chronological order by `creation_time`.

```php
function listCreditNotes(
    ?int $limit = 20,
    ?string $cursor = null,
    ?\DateTime $createdAtGte = null,
    ?\DateTime $createdAtGt = null,
    ?\DateTime $createdAtLt = null,
    ?\DateTime $createdAtLte = null
): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `?int` | Query, Optional | **Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` |
| `cursor` | `?string` | Query, Optional | - |
| `createdAtGte` | `?DateTime` | Query, Optional | - |
| `createdAtGt` | `?DateTime` | Query, Optional | - |
| `createdAtLt` | `?DateTime` | Query, Optional | - |
| `createdAtLte` | `?DateTime` | Query, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CreditNotes`](../../doc/models/credit-notes.md).

## Example Usage

```php
$limit = 20;

$creditNoteApi = $client->getCreditNoteApi();
$apiResponse = $creditNoteApi->listCreditNotes($limit);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CreditNotes:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |
| 401 | Unauthorized | [`AuthorizationErrorException`](../../doc/models/authorization-error-exception.md) |
| 404 | Not Found | `ApiException` |
| 409 | Conflict | [`IdempotencyRequestMismatchException`](../../doc/models/idempotency-request-mismatch-exception.md) |
| 413 | Content Too Large | `ApiException` |
| 429 | Too Many Requests | [`TooManyRequestsException`](../../doc/models/too-many-requests-exception.md) |
| 500 | Internal Server Error | [`ServerErrorException`](../../doc/models/server-error-exception.md) |


# Create-Credit-Note

This endpoint is used to create a single [`Credit Note`](/invoicing/credit-notes).

The credit note service period configuration supports two explicit modes:

1. Global service periods: Specify start_date and end_date at the credit note level.
   These dates will be applied to all line items uniformly.

2. Individual service periods: Specify start_date and end_date for each line item.
   When using this mode, ALL line items must have individual periods specified.

3. Default behavior: If no service periods are specified (neither global nor individual),
   the original invoice line item service periods will be used.

Note: Mixing global and individual service periods in the same request is not allowed
to prevent confusion.

Service period dates are normalized to the start of the day in the customer's timezone to ensure
consistent handling across different timezones.

Date Format: Use start_date and end_date with format "YYYY-MM-DD" (e.g., "2023-09-22")
to match other Orb APIs like /v1/invoice_line_items.

Note: Both start_date and end_date are inclusive - the service period will cover both
the start date and end date completely (from start of start_date to end of end_date).

```php
function createCreditNote(CreateCreditNoteParams $body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateCreditNoteParams`](../../doc/models/create-credit-note-params.md) | Body, Required | - |

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CreditNote`](../../doc/models/credit-note.md).

## Example Usage

```php
$body = CreateCreditNoteParamsBuilder::init(
    [
        CreditNoteLineItemParamsBuilder::init(
            '4khy3nwzktxv7',
            'amount0'
        )
            ->startDate(DateTimeHelper::fromSimpleDate('2023-09-22'))
            ->endDate(DateTimeHelper::fromSimpleDate('2023-09-22'))
            ->build()
    ],
    Reason1::DUPLICATE
)
    ->memo('An optional memo for my credit note.')
    ->startDate(DateTimeHelper::fromSimpleDate('2023-09-22'))
    ->endDate(DateTimeHelper::fromSimpleDate('2023-09-22'))
    ->build();

$creditNoteApi = $client->getCreditNoteApi();
$apiResponse = $creditNoteApi->createCreditNote($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CreditNote:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |
| 401 | Unauthorized | [`AuthorizationErrorException`](../../doc/models/authorization-error-exception.md) |
| 404 | Not Found | `ApiException` |
| 409 | Conflict | [`IdempotencyRequestMismatchException`](../../doc/models/idempotency-request-mismatch-exception.md) |
| 413 | Content Too Large | `ApiException` |
| 429 | Too Many Requests | [`TooManyRequestsException`](../../doc/models/too-many-requests-exception.md) |
| 500 | Internal Server Error | [`ServerErrorException`](../../doc/models/server-error-exception.md) |


# Fetch-Credit-Note

This endpoint is used to fetch a single [`Credit Note`](/invoicing/credit-notes) given an identifier.

```php
function fetchCreditNote(string $creditNoteId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `creditNoteId` | `string` | Template, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CreditNote`](../../doc/models/credit-note.md).

## Example Usage

```php
$creditNoteId = 'credit_note_id2';

$creditNoteApi = $client->getCreditNoteApi();
$apiResponse = $creditNoteApi->fetchCreditNote($creditNoteId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CreditNote:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `ApiException` |
| 401 | Unauthorized | [`AuthorizationErrorException`](../../doc/models/authorization-error-exception.md) |
| 404 | Not Found | `ApiException` |
| 409 | Conflict | [`IdempotencyRequestMismatchException`](../../doc/models/idempotency-request-mismatch-exception.md) |
| 413 | Content Too Large | `ApiException` |
| 429 | Too Many Requests | [`TooManyRequestsException`](../../doc/models/too-many-requests-exception.md) |
| 500 | Internal Server Error | [`ServerErrorException`](../../doc/models/server-error-exception.md) |

