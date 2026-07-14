# Invoice

An [`Invoice`](/core-concepts#invoice) is a fundamental billing entity, representing the request for payment for
a single subscription. This includes a set of line items, which correspond to prices in the subscription's plan and
can represent fixed recurring fees or usage-based fees. They are generated at the end of a billing period, or as
the result of an action, such as a cancellation.

```php
$invoiceApi = $client->getInvoiceApi();
```

## Class Name

`InvoiceApi`

## Methods

* [Create-Invoice-Line-Item](../../doc/controllers/invoice.md#create-invoice-line-item)
* [List-Invoices](../../doc/controllers/invoice.md#list-invoices)
* [Create-Invoice](../../doc/controllers/invoice.md#create-invoice)
* [List-Invoices-Summary](../../doc/controllers/invoice.md#list-invoices-summary)
* [Issue-Invoice-Summary](../../doc/controllers/invoice.md#issue-invoice-summary)
* [Fetch-Upcoming-Invoice](../../doc/controllers/invoice.md#fetch-upcoming-invoice)
* [Fetch-Invoice](../../doc/controllers/invoice.md#fetch-invoice)
* [Update-Invoice](../../doc/controllers/invoice.md#update-invoice)
* [Delete-Invoice-Line-Item](../../doc/controllers/invoice.md#delete-invoice-line-item)
* [Issue-Invoice](../../doc/controllers/invoice.md#issue-invoice)
* [Mark-Invoice-as-Paid](../../doc/controllers/invoice.md#mark-invoice-as-paid)
* [Pay-Invoice](../../doc/controllers/invoice.md#pay-invoice)
* [Regenerate-Invoice-Pdf](../../doc/controllers/invoice.md#regenerate-invoice-pdf)
* [Regenerate-Receipt-Pdf](../../doc/controllers/invoice.md#regenerate-receipt-pdf)
* [Void-Invoice](../../doc/controllers/invoice.md#void-invoice)


# Create-Invoice-Line-Item

This creates a one-off fixed fee invoice line item on an Invoice.
This can only be done for invoices that are in a `draft` status.

The behavior depends on which parameters are provided:

- If `item_id` is provided without `name`: The item is looked up by ID, and the item's name
  is used for the line item.
- If `name` is provided without `item_id`: An item with the given name is searched for in the account.
  If found, that item is used. If not found, a new item is created with that name.
  The new item's name is used for the line item.
- If both `item_id` and `name` are provided: The item is looked up by ID for association,
  but the provided `name` is used for the line item (not the item's name).

```php
function createInvoiceLineItem(CreateInvoiceLineItemParams $body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateInvoiceLineItemParams`](../../doc/models/create-invoice-line-item-params.md) | Body, Required | - |

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`InvoiceLineItem`](../../doc/models/invoice-line-item.md).

## Example Usage

```php
$body = CreateInvoiceLineItemParamsBuilder::init(
    DateTimeHelper::fromSimpleDateRequired('2023-09-22'),
    DateTimeHelper::fromSimpleDateRequired('2023-09-22'),
    1,
    '4khy3nwzktxv7',
    '12.00'
)
    ->name('Item Name')
    ->itemId('4khy3nwzktxv7')
    ->build();

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->createInvoiceLineItem($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'InvoiceLineItem:';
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


# List-Invoices

This endpoint returns a list of all [`Invoice`](/core-concepts#invoice)s for an account in a list format.

The list of invoices is ordered starting from the most recently issued invoice date. The response also includes
[`pagination_metadata`](/api-reference/pagination), which lets the caller retrieve the next page of results if they
exist.

By default, this only returns invoices that are `issued`, `paid`, or `synced`.

When fetching any `draft` invoices, this returns the last-computed invoice values for each draft invoice, which may
not always be up-to-date since Orb regularly refreshes invoices asynchronously.

If you don't need line item details, minimums, maximums, or discounts, prefer the
[list invoices summary](/api-reference/invoice/list-invoices-summary) endpoint for better performance.

```php
function listInvoices(
    ?string $customerId = null,
    ?string $externalCustomerId = null,
    ?string $subscriptionId = null,
    ?array $status = null,
    ?string $dueDateWindow = null,
    ?string $dateType = DateType::INVOICE_DATE,
    ?\DateTime $dueDate = null,
    ?\DateTime $dueDateGt = null,
    ?\DateTime $dueDateLt = null,
    ?string $amount = null,
    ?string $amountGt = null,
    ?string $amountLt = null,
    ?bool $isRecurring = null,
    ?int $limit = 20,
    ?string $cursor = null,
    ?\DateTime $invoiceDateGte = null,
    ?\DateTime $invoiceDateGt = null,
    ?\DateTime $invoiceDateLt = null,
    ?\DateTime $invoiceDateLte = null
): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customerId` | `?string` | Query, Optional | - |
| `externalCustomerId` | `?string` | Query, Optional | - |
| `subscriptionId` | `?string` | Query, Optional | - |
| `status` | [`?(string(Status23)[])`](../../doc/models/status-23.md) | Query, Optional | - |
| `dueDateWindow` | `?string` | Query, Optional | - |
| `dateType` | [`?string(DateType)`](../../doc/models/date-type.md) | Query, Optional | **Default**: `DateType::INVOICE_DATE` |
| `dueDate` | `?DateTime` | Query, Optional | - |
| `dueDateGt` | `?DateTime` | Query, Optional | - |
| `dueDateLt` | `?DateTime` | Query, Optional | - |
| `amount` | `?string` | Query, Optional | - |
| `amountGt` | `?string` | Query, Optional | - |
| `amountLt` | `?string` | Query, Optional | - |
| `isRecurring` | `?bool` | Query, Optional | - |
| `limit` | `?int` | Query, Optional | **Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` |
| `cursor` | `?string` | Query, Optional | - |
| `invoiceDateGte` | `?DateTime` | Query, Optional | - |
| `invoiceDateGt` | `?DateTime` | Query, Optional | - |
| `invoiceDateLt` | `?DateTime` | Query, Optional | - |
| `invoiceDateLte` | `?DateTime` | Query, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Invoices`](../../doc/models/invoices.md).

## Example Usage

```php
$dateType = DateType::INVOICE_DATE;

$limit = 20;

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->listInvoices(
    null,
    null,
    null,
    null,
    null,
    $dateType,
    null,
    null,
    null,
    null,
    null,
    null,
    null,
    $limit
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Invoices:';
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


# Create-Invoice

This endpoint is used to create a one-off invoice for a customer.

```php
function createInvoice(CreateOneOffInvoiceParams $body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateOneOffInvoiceParams`](../../doc/models/create-one-off-invoice-params.md) | Body, Required | - |

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Invoice`](../../doc/models/invoice.md).

## Example Usage

```php
$body = CreateOneOffInvoiceParamsBuilder::init(
    'USD',
    DateTimeHelper::fromSimpleDateRequired('2025-09-22'),
    [
        InvoiceLineItemParamsBuilder::init(
            DateTimeHelper::fromSimpleDateRequired('2023-09-22'),
            DateTimeHelper::fromSimpleDateRequired('2023-09-22'),
            1,
            'Line Item Name',
            '4khy3nwzktxv7',
            UnitConfigBuilder::init(
                'unit_amount6'
            )
                ->prorated(false)
                ->build()
        )->build()
    ]
)
    ->customerId('4khy3nwzktxv7')
    ->externalCustomerId('external-customer-id')
    ->memo('An optional memo for my invoice.')
    ->willAutoIssue(false)
    ->netTerms(0)
    ->dueDate(
        DateTimeHelper::fromSimpleDateRequired('2025-09-22')
    )
    ->build();

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->createInvoice($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Invoice:';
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


# List-Invoices-Summary

This is a lighter-weight endpoint that returns a list of all [`Invoice`](/core-concepts#invoice) summaries for an account in a
list format.

These invoice summaries do not include line item details, minimums, maximums, and discounts, making this endpoint more
efficient.

The list of invoices is ordered starting from the most recently issued invoice date. The response also includes
[`pagination_metadata`](/api-reference/pagination), which lets the caller retrieve the next page of results if they
exist.

By default, this only returns invoices that are `issued`, `paid`, or `synced`.

When fetching any `draft` invoices, this returns the last-computed invoice values for each draft invoice, which may
not always be up-to-date since Orb regularly refreshes invoices asynchronously.

```php
function listInvoicesSummary(
    ?string $customerId = null,
    ?string $externalCustomerId = null,
    ?string $subscriptionId = null,
    ?array $status = null,
    ?string $dueDateWindow = null,
    ?string $dateType = DateType::INVOICE_DATE,
    ?\DateTime $dueDate = null,
    ?\DateTime $dueDateGt = null,
    ?\DateTime $dueDateLt = null,
    ?string $amount = null,
    ?string $amountGt = null,
    ?string $amountLt = null,
    ?bool $isRecurring = null,
    ?int $limit = 20,
    ?string $cursor = null,
    ?\DateTime $invoiceDateGte = null,
    ?\DateTime $invoiceDateGt = null,
    ?\DateTime $invoiceDateLt = null,
    ?\DateTime $invoiceDateLte = null
): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customerId` | `?string` | Query, Optional | - |
| `externalCustomerId` | `?string` | Query, Optional | - |
| `subscriptionId` | `?string` | Query, Optional | - |
| `status` | [`?(string(Status23)[])`](../../doc/models/status-23.md) | Query, Optional | - |
| `dueDateWindow` | `?string` | Query, Optional | - |
| `dateType` | [`?string(DateType)`](../../doc/models/date-type.md) | Query, Optional | **Default**: `DateType::INVOICE_DATE` |
| `dueDate` | `?DateTime` | Query, Optional | - |
| `dueDateGt` | `?DateTime` | Query, Optional | - |
| `dueDateLt` | `?DateTime` | Query, Optional | - |
| `amount` | `?string` | Query, Optional | - |
| `amountGt` | `?string` | Query, Optional | - |
| `amountLt` | `?string` | Query, Optional | - |
| `isRecurring` | `?bool` | Query, Optional | - |
| `limit` | `?int` | Query, Optional | **Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` |
| `cursor` | `?string` | Query, Optional | - |
| `invoiceDateGte` | `?DateTime` | Query, Optional | - |
| `invoiceDateGt` | `?DateTime` | Query, Optional | - |
| `invoiceDateLt` | `?DateTime` | Query, Optional | - |
| `invoiceDateLte` | `?DateTime` | Query, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`InvoiceSummarys`](../../doc/models/invoice-summarys.md).

## Example Usage

```php
$dateType = DateType::INVOICE_DATE;

$limit = 20;

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->listInvoicesSummary(
    null,
    null,
    null,
    null,
    null,
    $dateType,
    null,
    null,
    null,
    null,
    null,
    null,
    null,
    $limit
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'InvoiceSummarys:';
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


# Issue-Invoice-Summary

This endpoint allows an eligible invoice to be issued manually. This is only possible with invoices where status is `draft`,
`will_auto_issue` is false, and an `eligible_to_issue_at` is a time in the past. Issuing an invoice could possibly trigger
side effects, some of which could be customer-visible (e.g. sending emails, auto-collecting payment,
syncing the invoice to external providers, etc).

This is a lighter-weight alternative to the issue invoice endpoint, returning an invoice summary without any line item details.

```php
function issueInvoiceSummary(string $invoiceId, ?IssueInvoiceRequestParams $body = null): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceId` | `string` | Template, Required | - |
| `body` | [`?IssueInvoiceRequestParams`](../../doc/models/issue-invoice-request-params.md) | Body, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`InvoiceSummary`](../../doc/models/invoice-summary.md).

## Example Usage

```php
$invoiceId = 'invoice_id0';

$body = IssueInvoiceRequestParamsBuilder::init()
    ->synchronous(true)
    ->build();

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->issueInvoiceSummary(
    $invoiceId,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'InvoiceSummary:';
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


# Fetch-Upcoming-Invoice

This endpoint can be used to fetch the upcoming [invoice](/core-concepts#invoice) for the current billing
period given a subscription.

```php
function fetchUpcomingInvoice(string $subscriptionId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `subscriptionId` | `string` | Query, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpcomingInvoice`](../../doc/models/upcoming-invoice.md).

## Example Usage

```php
$subscriptionId = 'subscription_id0';

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->fetchUpcomingInvoice($subscriptionId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UpcomingInvoice:';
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


# Fetch-Invoice

This endpoint is used to fetch an [`Invoice`](/core-concepts#invoice) given an identifier.

```php
function fetchInvoice(string $invoiceId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceId` | `string` | Template, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Invoice`](../../doc/models/invoice.md).

## Example Usage

```php
$invoiceId = 'invoice_id0';

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->fetchInvoice($invoiceId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Invoice:';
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


# Update-Invoice

This endpoint allows you to update the `metadata`, `net_terms`, `due_date`, `invoice_date`, and `auto_collection`
properties on an invoice. If you pass null for the metadata value, it will clear any existing metadata for that invoice.

`metadata` can be modified regardless of invoice state.
`net_terms`, `due_date`, `invoice_date`, and `auto_collection` can only be modified if the invoice is in a `draft` state.
`invoice_date` can only be modified for non-subscription invoices.

```php
function updateInvoice(string $invoiceId, UpdateInvoiceRequestParams $body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceId` | `string` | Template, Required | - |
| `body` | [`UpdateInvoiceRequestParams`](../../doc/models/update-invoice-request-params.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Invoice`](../../doc/models/invoice.md).

## Example Usage

```php
$invoiceId = 'invoice_id0';

$body = UpdateInvoiceRequestParamsBuilder::init()
    ->netTerms(0)
    ->dueDate(
        DateTimeHelper::fromSimpleDateRequired('2023-09-22')
    )
    ->invoiceDate(
        DateTimeHelper::fromSimpleDateRequired('2023-09-22')
    )
    ->build();

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->updateInvoice(
    $invoiceId,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Invoice:';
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


# Delete-Invoice-Line-Item

This endpoint deletes an invoice line item from a draft invoice.

This endpoint only allows deletion of one-off line items (not subscription-based line items).
The invoice must be in a draft status for this operation to succeed.

```php
function deleteInvoiceLineItem(string $invoiceId, string $lineItemId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceId` | `string` | Template, Required | - |
| `lineItemId` | `string` | Template, Required | - |

## Response Type

**204**: No Content

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$invoiceId = 'invoice_id0';

$lineItemId = 'line_item_id8';

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->deleteInvoiceLineItem(
    $invoiceId,
    $lineItemId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'void:';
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


# Issue-Invoice

This endpoint allows an eligible invoice to be issued manually. This is only possible with invoices where status is `draft`,
`will_auto_issue` is false, and an `eligible_to_issue_at` is a time in the past. Issuing an invoice could possibly trigger
side effects, some of which could be customer-visible (e.g. sending emails, auto-collecting payment,
syncing the invoice to external providers, etc).

```php
function issueInvoice(string $invoiceId, ?IssueInvoiceRequestParams $body = null): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceId` | `string` | Template, Required | - |
| `body` | [`?IssueInvoiceRequestParams`](../../doc/models/issue-invoice-request-params.md) | Body, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Invoice`](../../doc/models/invoice.md).

## Example Usage

```php
$invoiceId = 'invoice_id0';

$body = IssueInvoiceRequestParamsBuilder::init()
    ->synchronous(true)
    ->build();

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->issueInvoice(
    $invoiceId,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Invoice:';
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


# Mark-Invoice-as-Paid

This endpoint allows an invoice's status to be set to the `paid` status. This can only be done to invoices that are in
the `issued` or `synced` status.

```php
function markInvoiceAsPaid(string $invoiceId, MarkAsPaidRequestParams $body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceId` | `string` | Template, Required | - |
| `body` | [`MarkAsPaidRequestParams`](../../doc/models/mark-as-paid-request-params.md) | Body, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Invoice`](../../doc/models/invoice.md).

## Example Usage

```php
$invoiceId = 'invoice_id0';

$body = MarkAsPaidRequestParamsBuilder::init(
    DateTimeHelper::fromSimpleDateRequired('2023-09-22')
)
    ->externalId('external_payment_id_123')
    ->build();

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->markInvoiceAsPaid(
    $invoiceId,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Invoice:';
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


# Pay-Invoice

This endpoint collects payment for an invoice. By default, it uses the customer's default payment method.
Optionally, a shared payment token (SPT) can be provided to pay using agent-granted credentials instead.
This action can only be taken on invoices with status "issued".

```php
function payInvoice(string $invoiceId, ?PayInvoiceParams $body = null): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceId` | `string` | Template, Required | - |
| `body` | [`?PayInvoiceParams`](../../doc/models/pay-invoice-params.md) | Body, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Invoice`](../../doc/models/invoice.md).

## Example Usage

```php
$invoiceId = 'invoice_id0';

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->payInvoice($invoiceId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Invoice:';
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


# Regenerate-Invoice-Pdf

This endpoint triggers a regeneration of the PDF for a finalized invoice.

The invoice must be finalized (`issued`, `paid`, `synced`, or `void`) and must already have an
existing PDF. The original PDF is archived (not permanently deleted) to maintain an audit trail.

**Important Legal Considerations:**

Regenerating invoice PDFs may not be permitted in all jurisdictions. Many tax authorities require
that issued invoices remain unmodified. Before using this endpoint, ensure that:

- Your local tax regulations permit modification of issued billing documents
- You have a legitimate business reason (e.g., fixing template errors, updating branding)
- You maintain proper records of the original PDF (archived automatically by Orb)

Recommended use cases:

- Correcting template rendering issues
- Applying updated company branding
- Updating customer data that was incorrect at issuance

```php
function regenerateInvoicePdf(string $invoiceId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceId` | `string` | Template, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Invoice`](../../doc/models/invoice.md).

## Example Usage

```php
$invoiceId = 'invoice_id0';

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->regenerateInvoicePdf($invoiceId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Invoice:';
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


# Regenerate-Receipt-Pdf

This endpoint triggers a regeneration of the receipt PDF for a paid invoice.

The invoice must be in `paid` status and must already have an existing receipt PDF.
The original PDF is archived (not permanently deleted) to maintain an audit trail.

**Important Legal Considerations:**

Regenerating receipt PDFs may not be permitted in all jurisdictions. Many tax authorities require
that issued receipts remain unmodified. Before using this endpoint, ensure that:

- Your local tax regulations permit modification of issued billing documents
- You have a legitimate business reason (e.g., fixing template errors, updating branding)
- You maintain proper records of the original PDF (archived automatically by Orb)

Recommended use cases:

- Correcting template rendering issues
- Applying updated company branding
- Updating customer data that was incorrect at issuance

```php
function regenerateReceiptPdf(string $invoiceId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceId` | `string` | Template, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Invoice`](../../doc/models/invoice.md).

## Example Usage

```php
$invoiceId = 'invoice_id0';

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->regenerateReceiptPdf($invoiceId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Invoice:';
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


# Void-Invoice

This endpoint allows an invoice's status to be set to the `void` status. This can only be done to invoices that are in
the `issued` status.

If the associated invoice has used the customer balance to change the amount due, the customer balance operation
will be reverted. For example, if the invoice used \$10 of customer balance, that amount will be added back to the
customer balance upon voiding.

If the invoice was used to purchase a credit block, but the invoice is not yet paid, the credit block will be voided. If the
invoice was created due to a top-up, the top-up will be disabled.

```php
function voidInvoice(string $invoiceId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceId` | `string` | Template, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Invoice`](../../doc/models/invoice.md).

## Example Usage

```php
$invoiceId = 'invoice_id0';

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->voidInvoice($invoiceId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Invoice:';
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

