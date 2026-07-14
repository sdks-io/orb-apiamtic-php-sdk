# Credit

The [Credit Ledger Entry resource](/product-catalog/prepurchase) models prepaid credits within Orb.

```php
$creditApi = $client->getCreditApi();
```

## Class Name

`CreditApi`

## Methods

* [Fetch-Credit-Block](../../doc/controllers/credit.md#fetch-credit-block)
* [Delete-Credit-Block](../../doc/controllers/credit.md#delete-credit-block)
* [List-Credit-Block-Invoices](../../doc/controllers/credit.md#list-credit-block-invoices)
* [Fetch-Customer-Credits-External-Id](../../doc/controllers/credit.md#fetch-customer-credits-external-id)
* [Fetch-Customer-Credits-Ledger-External-Id](../../doc/controllers/credit.md#fetch-customer-credits-ledger-external-id)
* [Create-Ledger-Entry-External-Id](../../doc/controllers/credit.md#create-ledger-entry-external-id)
* [List-Top-Ups-External-Id](../../doc/controllers/credit.md#list-top-ups-external-id)
* [Create-Top-Up-External-Id](../../doc/controllers/credit.md#create-top-up-external-id)
* [Delete-Top-Up-External-Id](../../doc/controllers/credit.md#delete-top-up-external-id)
* [Fetch-Customer-Credits](../../doc/controllers/credit.md#fetch-customer-credits)
* [Fetch-Customer-Credits-Ledger](../../doc/controllers/credit.md#fetch-customer-credits-ledger)
* [Create-Ledger-Entry](../../doc/controllers/credit.md#create-ledger-entry)
* [List-Top-Ups](../../doc/controllers/credit.md#list-top-ups)
* [Create-Top-Up](../../doc/controllers/credit.md#create-top-up)
* [Delete-Top-Up](../../doc/controllers/credit.md#delete-top-up)


# Fetch-Credit-Block

This endpoint returns a credit block identified by its block_id.

```php
function fetchCreditBlock(string $blockId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `blockId` | `string` | Template, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CreditBlock`](../../doc/models/credit-block.md).

## Example Usage

```php
$blockId = 'block_id8';

$creditApi = $client->getCreditApi();
$apiResponse = $creditApi->fetchCreditBlock($blockId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CreditBlock:';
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


# Delete-Credit-Block

This endpoint deletes a credit block by its ID.

When a credit block is deleted:

- The block is removed from the customer's credit ledger.
- Any usage of the credit block is reversed, and the ledger is replayed as if the block never existed.
- If invoices were generated from the purchase of the credit block, they will be deleted if in draft status,
  voided if issued, or a credit note will be issued if the invoice is paid.

<Note>
Issued invoices that had credits applied from this block will not be regenerated, but the ledger will
reflect the state as if credits from the deleted block were never applied.
</Note>


```php
function deleteCreditBlock(string $blockId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `blockId` | `string` | Template, Required | - |

## Response Type

**204**: No Content

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$blockId = 'block_id8';

$creditApi = $client->getCreditApi();
$apiResponse = $creditApi->deleteCreditBlock($blockId);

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


# List-Credit-Block-Invoices

This endpoint returns the credit block and its associated purchasing invoices.

If a credit block was purchased (as opposed to being manually added),
this endpoint returns the invoices that were created to charge the customer for the credit block.
For credit blocks with payment schedules spanning multiple periods (e.g., monthly payments over 12 months),
multiple invoices will be returned.

For credit blocks created by subscription allocation prices, this endpoint returns the subscription
invoice containing the allocation line item that created the block.

If the credit block was not purchased (e.g., manual increment), an empty invoices list is returned.

**Note: This endpoint is currently experimental and its interface may change in future releases.
Please contact support before building production integrations against this endpoint.**

```php
function listCreditBlockInvoices(string $blockId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `blockId` | `string` | Template, Required | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CreditBlockInvoicesResponse`](../../doc/models/credit-block-invoices-response.md).

## Example Usage

```php
$blockId = 'block_id8';

$creditApi = $client->getCreditApi();
$apiResponse = $creditApi->listCreditBlockInvoices($blockId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CreditBlockInvoicesResponse:';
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


# Fetch-Customer-Credits-External-Id

Returns a paginated list of unexpired, non-zero credit blocks for a customer.

If `include_all_blocks` is set to `true`, all credit blocks (including expired and depleted blocks) will be included in
the response.

Note that `currency` defaults to credits if not specified. To use a real world currency, set `currency` to an ISO 4217 string.

Results can be filtered by the block's `effective_date` using the `effective_date[gte]`, `effective_date[gt]`,
`effective_date[lt]`, and `effective_date[lte]` query parameters. This filters on when the credit block
becomes effective, which may differ from creation time for backdated credits.

```php
function fetchCustomerCreditsExternalId(
    ?string $externalCustomerId,
    ?int $limit = 20,
    ?string $cursor = null,
    ?string $currency = null,
    ?bool $includeAllBlocks = false,
    ?\DateTime $effectiveDateGte = null,
    ?\DateTime $effectiveDateGt = null,
    ?\DateTime $effectiveDateLt = null,
    ?\DateTime $effectiveDateLte = null
): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `externalCustomerId` | `?string` | Template, Required | - |
| `limit` | `?int` | Query, Optional | **Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` |
| `cursor` | `?string` | Query, Optional | - |
| `currency` | `?string` | Query, Optional | - |
| `includeAllBlocks` | `?bool` | Query, Optional | **Default**: `false` |
| `effectiveDateGte` | `?DateTime` | Query, Optional | - |
| `effectiveDateGt` | `?DateTime` | Query, Optional | - |
| `effectiveDateLt` | `?DateTime` | Query, Optional | - |
| `effectiveDateLte` | `?DateTime` | Query, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CustomerCreditBalances`](../../doc/models/customer-credit-balances.md).

## Example Usage

```php
$externalCustomerId = 'external_customer_id6';

$limit = 20;

$includeAllBlocks = false;

$creditApi = $client->getCreditApi();
$apiResponse = $creditApi->fetchCustomerCreditsExternalId(
    $externalCustomerId,
    $limit,
    null,
    null,
    $includeAllBlocks
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CustomerCreditBalances:';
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


# Fetch-Customer-Credits-Ledger-External-Id

The credits ledger provides _auditing_ functionality over Orb's credits system with a list of actions that have
taken place to modify a customer's credit balance. This [paginated endpoint](/api-reference/pagination) lists these
entries, starting from the most recent ledger entry.

More details on using Orb's real-time credit feature are [here](/product-catalog/prepurchase).

There are four major types of modifications to credit balance, detailed below.

## Increment

Credits (which optionally expire on a future date) can be added via the API
([Add Ledger Entry](create-ledger-entry)). The ledger entry for such an action will always contain the total
eligible starting and ending balance for the customer at the time the entry was added to the ledger.

## Decrement

Deductions can occur as a result of an API call to create a ledger entry (see
[Add Ledger Entry](create-ledger-entry)), or automatically as a result of incurring usage. Both ledger entries
present the `decrement` entry type.

As usage for a customer is reported into Orb, credits may be deducted according to the customer's plan
configuration. An automated deduction of this type will result in a ledger entry, also with a starting and ending
balance. Each day's usage for a particular price, invoice, and block will be grouped into a single entry.

By default, Orb uses an algorithm that automatically deducts from the *soonest expiring credit block* first in
order to ensure that all credits are utilized appropriately. As an example, if trial credits with an expiration date
of 2 weeks from now are present for a customer, they will be used before any deductions take place from a
non-expiring credit block.

If there are multiple blocks with the same expiration date, Orb will deduct from the block with the
*lower cost basis* first (e.g. trial credits with a \$0 cost basis before paid credits with a \$5.00 cost basis).

It's also possible for a single usage event's deduction to _span_ credit blocks. In this case, Orb will deduct from
the next block, ending at the credit block which consists of unexpiring credits. Each of these deductions will lead
to a _separate_ ledger entry, one per credit block that is deducted from. By default, the customer's total credit
balance in Orb can be negative as a result of a decrement.

## Expiration change

The expiry of credits can be changed as a result of the API (See [Add Ledger Entry](create-ledger-entry)). This will
create a ledger entry that specifies the balance as well as the initial and target expiry dates.

Note that for this entry type, `starting_balance` will equal `ending_balance`, and the `amount` represents the
balance transferred. The credit block linked to the ledger entry is the source credit block from which there was an
expiration change.

## Credits expiry

When a set of credits expire on pre-set expiration date, the customer's balance automatically reflects this change
and adds an entry to the ledger indicating this event. Note that credit expiry should always happen close to a date
boundary in the customer's timezone.

## Void initiated

Credit blocks can be voided via the API. The `amount` on this entry corresponds to the number of credits that were
remaining in the block at time of void. `void_reason` will be populated if the void is created with a reason.

## Void

When a set of credits is voided, the customer's balance automatically reflects this change and adds an entry to the
ledger indicating this event.

## Amendment

When credits are added to a customer's balance as a result of a correction, this entry will be added to the ledger
to indicate the adjustment of credits.

```php
function fetchCustomerCreditsLedgerExternalId(
    ?string $externalCustomerId,
    ?int $limit = 20,
    ?string $cursor = null,
    ?string $currency = null,
    ?string $minimumAmount = null,
    ?string $entryType = null,
    ?string $entryStatus = null,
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
| `externalCustomerId` | `?string` | Template, Required | - |
| `limit` | `?int` | Query, Optional | **Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 500` |
| `cursor` | `?string` | Query, Optional | - |
| `currency` | `?string` | Query, Optional | - |
| `minimumAmount` | `?string` | Query, Optional | - |
| `entryType` | [`?string(EntryType)`](../../doc/models/entry-type.md) | Query, Optional | - |
| `entryStatus` | [`?string(EntryStatus)`](../../doc/models/entry-status.md) | Query, Optional | - |
| `createdAtGte` | `?DateTime` | Query, Optional | - |
| `createdAtGt` | `?DateTime` | Query, Optional | - |
| `createdAtLt` | `?DateTime` | Query, Optional | - |
| `createdAtLte` | `?DateTime` | Query, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CreditLedgerEntries`](../../doc/models/credit-ledger-entries.md).

## Example Usage

```php
$externalCustomerId = 'external_customer_id6';

$limit = 20;

$creditApi = $client->getCreditApi();
$apiResponse = $creditApi->fetchCustomerCreditsLedgerExternalId(
    $externalCustomerId,
    $limit
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CreditLedgerEntries:';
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


# Create-Ledger-Entry-External-Id

This endpoint allows you to create a new ledger entry for a specified customer's balance. This can be used to
increment balance, deduct credits, and change the expiry date of existing credits.

## Effects of adding a ledger entry

1. After calling this endpoint, [Fetch Credit Balance](fetch-customer-credits) will return a credit block that
   represents the changes (i.e. balance changes or transfers).
2. A ledger entry will be added to the credits ledger for this customer, and therefore returned in the
   [View Credits Ledger](fetch-customer-credits-ledger) response as well as serialized in the response to this request. In
   the case of deductions without a specified block, multiple ledger entries may be created if the deduction spans
   credit blocks.
3. If `invoice_settings` is specified, an invoice will be created that reflects the cost of the credits (based on
   `amount` and `per_unit_cost_basis`).

## Adding credits

Adding credits is done by creating an entry of type `increment`. This requires the caller to specify a number of
credits as well as an optional expiry date in `YYYY-MM-DD` format. Orb also recommends specifying a description
to assist with auditing. When adding credits, the caller can also specify a cost basis per-credit, to indicate
how much in USD a customer paid for a single credit in a block. This can later be used for revenue recognition.

The following snippet illustrates a sample request body to increment credits which will expire in January of 2022.

```json
{
  "entry_type": "increment",
  "amount": 100,
  "expiry_date": "2022-12-28",
  "per_unit_cost_basis": "0.20",
  "description": "Purchased 100 credits"
}
```

Note that an `increment` entry always creates a new credit block (defined by the optional `effective_date` and
`expiry_date`); it never modifies an existing block.

### Invoicing for credits

By default, Orb manipulates the credit ledger but does not charge for credits. However, if you pass
`invoice_settings` in the body of this request, Orb will also generate a one-off invoice for the customer for the
credits pre-purchase. Note that you _must_ provide the `per_unit_cost_basis`, since the total charges on the
invoice are calculated by multiplying the cost basis with the number of credit units added. If you invoice or handle payment
of credits outside of Orb (i.e. marketplace customers), set `mark_as_paid` in the `invoice_settings` to `true` to prevent
duplicate invoicing effects.

* if `per_unit_cost_basis` is greater than zero, an invoice will be generated and `invoice_settings` must be included
* if `invoice_settings` is passed, one of either `custom_due_date` or `net_terms` is required to determine the due date

## Deducting Credits

Orb allows you to deduct credits from a customer by creating an entry of type `decrement`. A `decrement` entry
records credits as usage and immediately recognizes revenue at the block's `per_unit_cost_basis`.

For most credit removals, use `void` (no revenue impact) or `expiration_change` (revenue recognized on expiration)
instead. Only use `decrement` when credits were genuinely consumed outside of normal event ingestion.

Orb matches the algorithm for automatic deductions for determining which credit blocks to decrement from. In the
case that the deduction leads to multiple ledger entries, the response from this endpoint will be the final
deduction. Orb also optionally allows specifying a description to assist with auditing.

The following snippet illustrates a sample request body to decrement credits.

```json
{
  "entry_type": "decrement",
  "amount": 20,
  "description": "Removing excess credits"
}
```

## Changing credits expiry

If you'd like to change when existing credits expire, you should create a ledger entry of type `expiration_change`.
For this entry, the required parameter `expiry_date` identifies the _originating_ block, and the required parameter
`target_expiry_date` identifies when the transferred credits should now expire. A new credit block will be created
with expiry date `target_expiry_date`, with the same cost basis data as the original credit block, if present.

Note that the balance of the block with the given `expiry_date` must be at least equal to the desired transfer
amount determined by the `amount` parameter.

The following snippet illustrates a sample request body to extend the expiration date of credits by one year:

```json
{
  "entry_type": "expiration_change",
  "amount": 10,
  "expiry_date": "2022-12-28",
  "block_id": "UiUhFWeLHPrBY4Ad",
  "target_expiry_date": "2023-12-28",
  "description": "Extending credit validity"
}
```

## Voiding credits

If you'd like to void a credit block, create a ledger entry of type `void`. For this entry, `block_id` is required
to identify the block, and `amount` indicates how many credits to void, up to the block's initial balance. Pass
in a `void_reason` of `refund` if the void is due to a refund.

## Amendment

If you'd like to undo a decrement on a credit block, create a ledger entry of type `amendment`. For this entry, `block_id`
is required to identify the block that was originally decremented from, and `amount` indicates how many credits to return
to the customer, up to the block's initial balance.

```php
function createLedgerEntryExternalId(?string $externalCustomerId, $body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `externalCustomerId` | `?string` | Template, Required | - |
| `body` | [AddIncrementCreditLedgerEntryRequestParams](../../doc/models/add-increment-credit-ledger-entry-request-params.md)\|[AddDecrementCreditLedgerEntryRequestParams](../../doc/models/add-decrement-credit-ledger-entry-request-params.md)\|[AddExpirationChangeCreditLedgerEntryRequestParams](../../doc/models/add-expiration-change-credit-ledger-entry-request-params.md)\|[AddVoidCreditLedgerEntryRequestParams](../../doc/models/add-void-credit-ledger-entry-request-params.md)\|[AddAmendmentCreditLedgerEntryRequestParams](../../doc/models/add-amendment-credit-ledger-entry-request-params.md) | Body, Required | - |

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `IncrementLedgerEntry|DecrementLedgerEntry|ExpirationChangeLedgerEntry|CreditBlockExpiryLedgerEntry|VoidLedgerEntry|VoidInitiatedLedgerEntry|AmendmentLedgerEntry`.

## Example Usage

```php
$externalCustomerId = 'external_customer_id6';

$body = AddIncrementCreditLedgerEntryRequestParamsBuilder::init(
    230.24
)->build();

$creditApi = $client->getCreditApi();
$apiResponse = $creditApi->createLedgerEntryExternalId(
    $externalCustomerId,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'IncrementLedgerEntry|DecrementLedgerEntry|ExpirationChangeLedgerEntry|CreditBlockExpiryLedgerEntry|VoidLedgerEntry|VoidInitiatedLedgerEntry|AmendmentLedgerEntry:';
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


# List-Top-Ups-External-Id

```php
function listTopUpsExternalId(
    ?string $externalCustomerId,
    ?int $limit = 20,
    ?string $cursor = null
): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `externalCustomerId` | `?string` | Template, Required | - |
| `limit` | `?int` | Query, Optional | **Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` |
| `cursor` | `?string` | Query, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TopUps`](../../doc/models/top-ups.md).

## Example Usage

```php
$externalCustomerId = 'external_customer_id6';

$limit = 20;

$creditApi = $client->getCreditApi();
$apiResponse = $creditApi->listTopUpsExternalId(
    $externalCustomerId,
    $limit
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TopUps:';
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


# Create-Top-Up-External-Id

This endpoint allows you to create a new top-up for a specified customer's balance.
While this top-up is active, the customer's balance will added in increments of
the specified amount whenever the balance reaches the specified threshold.

If a top-up already exists for this customer in the same currency,
the existing top-up will be replaced.

```php
function createTopUpExternalId(?string $externalCustomerId, AddCreditTopUpRequestParams $body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `externalCustomerId` | `?string` | Template, Required | - |
| `body` | [`AddCreditTopUpRequestParams`](../../doc/models/add-credit-top-up-request-params.md) | Body, Required | - |

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TopUp`](../../doc/models/top-up.md).

## Example Usage

```php
$externalCustomerId = 'external_customer_id6';

$body = AddCreditTopUpRequestParamsBuilder::init(
    'currency6',
    'threshold4',
    'amount8',
    'per_unit_cost_basis4',
    NewTopUpInvoiceSettings2Builder::init(
        false,
        26
    )
        ->requireSuccessfulPayment(false)
        ->build()
)->build();

$creditApi = $client->getCreditApi();
$apiResponse = $creditApi->createTopUpExternalId(
    $externalCustomerId,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TopUp:';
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


# Delete-Top-Up-External-Id

This deactivates the top-up and voids any invoices associated with pending credit blocks purchased through the top-up.

```php
function deleteTopUpExternalId(string $topUpId, ?string $externalCustomerId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `topUpId` | `string` | Template, Required | - |
| `externalCustomerId` | `?string` | Template, Required | - |

## Response Type

**204**: No Content

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$topUpId = 'top_up_id4';

$externalCustomerId = 'external_customer_id6';

$creditApi = $client->getCreditApi();
$apiResponse = $creditApi->deleteTopUpExternalId(
    $topUpId,
    $externalCustomerId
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


# Fetch-Customer-Credits

Returns a paginated list of unexpired, non-zero credit blocks for a customer.

If `include_all_blocks` is set to `true`, all credit blocks (including expired and depleted blocks) will be included in
the response.

Note that `currency` defaults to credits if not specified. To use a real world currency, set `currency` to an ISO 4217 string.

Results can be filtered by the block's `effective_date` using the `effective_date[gte]`, `effective_date[gt]`,
`effective_date[lt]`, and `effective_date[lte]` query parameters. This filters on when the credit block
becomes effective, which may differ from creation time for backdated credits.

```php
function fetchCustomerCredits(
    ?string $customerId,
    ?int $limit = 20,
    ?string $cursor = null,
    ?string $currency = null,
    ?bool $includeAllBlocks = false,
    ?\DateTime $effectiveDateGte = null,
    ?\DateTime $effectiveDateGt = null,
    ?\DateTime $effectiveDateLt = null,
    ?\DateTime $effectiveDateLte = null
): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customerId` | `?string` | Template, Required | - |
| `limit` | `?int` | Query, Optional | **Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` |
| `cursor` | `?string` | Query, Optional | - |
| `currency` | `?string` | Query, Optional | - |
| `includeAllBlocks` | `?bool` | Query, Optional | **Default**: `false` |
| `effectiveDateGte` | `?DateTime` | Query, Optional | - |
| `effectiveDateGt` | `?DateTime` | Query, Optional | - |
| `effectiveDateLt` | `?DateTime` | Query, Optional | - |
| `effectiveDateLte` | `?DateTime` | Query, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CustomerCreditBalances`](../../doc/models/customer-credit-balances.md).

## Example Usage

```php
$customerId = 'customer_id8';

$limit = 20;

$includeAllBlocks = false;

$creditApi = $client->getCreditApi();
$apiResponse = $creditApi->fetchCustomerCredits(
    $customerId,
    $limit,
    null,
    null,
    $includeAllBlocks
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CustomerCreditBalances:';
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


# Fetch-Customer-Credits-Ledger

The credits ledger provides _auditing_ functionality over Orb's credits system with a list of actions that have
taken place to modify a customer's credit balance. This [paginated endpoint](/api-reference/pagination) lists these
entries, starting from the most recent ledger entry.

More details on using Orb's real-time credit feature are [here](/product-catalog/prepurchase).

There are four major types of modifications to credit balance, detailed below.

## Increment

Credits (which optionally expire on a future date) can be added via the API
([Add Ledger Entry](create-ledger-entry)). The ledger entry for such an action will always contain the total
eligible starting and ending balance for the customer at the time the entry was added to the ledger.

## Decrement

Deductions can occur as a result of an API call to create a ledger entry (see
[Add Ledger Entry](create-ledger-entry)), or automatically as a result of incurring usage. Both ledger entries
present the `decrement` entry type.

As usage for a customer is reported into Orb, credits may be deducted according to the customer's plan
configuration. An automated deduction of this type will result in a ledger entry, also with a starting and ending
balance. Each day's usage for a particular price, invoice, and block will be grouped into a single entry.

By default, Orb uses an algorithm that automatically deducts from the *soonest expiring credit block* first in
order to ensure that all credits are utilized appropriately. As an example, if trial credits with an expiration date
of 2 weeks from now are present for a customer, they will be used before any deductions take place from a
non-expiring credit block.

If there are multiple blocks with the same expiration date, Orb will deduct from the block with the
*lower cost basis* first (e.g. trial credits with a \$0 cost basis before paid credits with a \$5.00 cost basis).

It's also possible for a single usage event's deduction to _span_ credit blocks. In this case, Orb will deduct from
the next block, ending at the credit block which consists of unexpiring credits. Each of these deductions will lead
to a _separate_ ledger entry, one per credit block that is deducted from. By default, the customer's total credit
balance in Orb can be negative as a result of a decrement.

## Expiration change

The expiry of credits can be changed as a result of the API (See [Add Ledger Entry](create-ledger-entry)). This will
create a ledger entry that specifies the balance as well as the initial and target expiry dates.

Note that for this entry type, `starting_balance` will equal `ending_balance`, and the `amount` represents the
balance transferred. The credit block linked to the ledger entry is the source credit block from which there was an
expiration change.

## Credits expiry

When a set of credits expire on pre-set expiration date, the customer's balance automatically reflects this change
and adds an entry to the ledger indicating this event. Note that credit expiry should always happen close to a date
boundary in the customer's timezone.

## Void initiated

Credit blocks can be voided via the API. The `amount` on this entry corresponds to the number of credits that were
remaining in the block at time of void. `void_reason` will be populated if the void is created with a reason.

## Void

When a set of credits is voided, the customer's balance automatically reflects this change and adds an entry to the
ledger indicating this event.

## Amendment

When credits are added to a customer's balance as a result of a correction, this entry will be added to the ledger
to indicate the adjustment of credits.

```php
function fetchCustomerCreditsLedger(
    ?string $customerId,
    ?int $limit = 20,
    ?string $cursor = null,
    ?string $currency = null,
    ?string $minimumAmount = null,
    ?string $entryType = null,
    ?string $entryStatus = null,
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
| `customerId` | `?string` | Template, Required | - |
| `limit` | `?int` | Query, Optional | **Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 500` |
| `cursor` | `?string` | Query, Optional | - |
| `currency` | `?string` | Query, Optional | - |
| `minimumAmount` | `?string` | Query, Optional | - |
| `entryType` | [`?string(EntryType)`](../../doc/models/entry-type.md) | Query, Optional | - |
| `entryStatus` | [`?string(EntryStatus)`](../../doc/models/entry-status.md) | Query, Optional | - |
| `createdAtGte` | `?DateTime` | Query, Optional | - |
| `createdAtGt` | `?DateTime` | Query, Optional | - |
| `createdAtLt` | `?DateTime` | Query, Optional | - |
| `createdAtLte` | `?DateTime` | Query, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CreditLedgerEntries`](../../doc/models/credit-ledger-entries.md).

## Example Usage

```php
$customerId = 'customer_id8';

$limit = 20;

$creditApi = $client->getCreditApi();
$apiResponse = $creditApi->fetchCustomerCreditsLedger(
    $customerId,
    $limit
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CreditLedgerEntries:';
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


# Create-Ledger-Entry

This endpoint allows you to create a new ledger entry for a specified customer's balance. This can be used to
increment balance, deduct credits, and change the expiry date of existing credits.

## Effects of adding a ledger entry

1. After calling this endpoint, [Fetch Credit Balance](fetch-customer-credits) will return a credit block that
   represents the changes (i.e. balance changes or transfers).
2. A ledger entry will be added to the credits ledger for this customer, and therefore returned in the
   [View Credits Ledger](fetch-customer-credits-ledger) response as well as serialized in the response to this request. In
   the case of deductions without a specified block, multiple ledger entries may be created if the deduction spans
   credit blocks.
3. If `invoice_settings` is specified, an invoice will be created that reflects the cost of the credits (based on
   `amount` and `per_unit_cost_basis`).

## Adding credits

Adding credits is done by creating an entry of type `increment`. This requires the caller to specify a number of
credits as well as an optional expiry date in `YYYY-MM-DD` format. Orb also recommends specifying a description
to assist with auditing. When adding credits, the caller can also specify a cost basis per-credit, to indicate
how much in USD a customer paid for a single credit in a block. This can later be used for revenue recognition.

The following snippet illustrates a sample request body to increment credits which will expire in January of 2022.

```json
{
  "entry_type": "increment",
  "amount": 100,
  "expiry_date": "2022-12-28",
  "per_unit_cost_basis": "0.20",
  "description": "Purchased 100 credits"
}
```

Note that an `increment` entry always creates a new credit block (defined by the optional `effective_date` and
`expiry_date`); it never modifies an existing block.

### Invoicing for credits

By default, Orb manipulates the credit ledger but does not charge for credits. However, if you pass
`invoice_settings` in the body of this request, Orb will also generate a one-off invoice for the customer for the
credits pre-purchase. Note that you _must_ provide the `per_unit_cost_basis`, since the total charges on the
invoice are calculated by multiplying the cost basis with the number of credit units added. If you invoice or handle payment
of credits outside of Orb (i.e. marketplace customers), set `mark_as_paid` in the `invoice_settings` to `true` to prevent
duplicate invoicing effects.

* if `per_unit_cost_basis` is greater than zero, an invoice will be generated and `invoice_settings` must be included
* if `invoice_settings` is passed, one of either `custom_due_date` or `net_terms` is required to determine the due date

## Deducting Credits

Orb allows you to deduct credits from a customer by creating an entry of type `decrement`. A `decrement` entry
records credits as usage and immediately recognizes revenue at the block's `per_unit_cost_basis`.

For most credit removals, use `void` (no revenue impact) or `expiration_change` (revenue recognized on expiration)
instead. Only use `decrement` when credits were genuinely consumed outside of normal event ingestion.

Orb matches the algorithm for automatic deductions for determining which credit blocks to decrement from. In the
case that the deduction leads to multiple ledger entries, the response from this endpoint will be the final
deduction. Orb also optionally allows specifying a description to assist with auditing.

The following snippet illustrates a sample request body to decrement credits.

```json
{
  "entry_type": "decrement",
  "amount": 20,
  "description": "Removing excess credits"
}
```

## Changing credits expiry

If you'd like to change when existing credits expire, you should create a ledger entry of type `expiration_change`.
For this entry, the required parameter `expiry_date` identifies the _originating_ block, and the required parameter
`target_expiry_date` identifies when the transferred credits should now expire. A new credit block will be created
with expiry date `target_expiry_date`, with the same cost basis data as the original credit block, if present.

Note that the balance of the block with the given `expiry_date` must be at least equal to the desired transfer
amount determined by the `amount` parameter.

The following snippet illustrates a sample request body to extend the expiration date of credits by one year:

```json
{
  "entry_type": "expiration_change",
  "amount": 10,
  "expiry_date": "2022-12-28",
  "block_id": "UiUhFWeLHPrBY4Ad",
  "target_expiry_date": "2023-12-28",
  "description": "Extending credit validity"
}
```

## Voiding credits

If you'd like to void a credit block, create a ledger entry of type `void`. For this entry, `block_id` is required
to identify the block, and `amount` indicates how many credits to void, up to the block's initial balance. Pass
in a `void_reason` of `refund` if the void is due to a refund.

## Amendment

If you'd like to undo a decrement on a credit block, create a ledger entry of type `amendment`. For this entry, `block_id`
is required to identify the block that was originally decremented from, and `amount` indicates how many credits to return
to the customer, up to the block's initial balance.

```php
function createLedgerEntry(?string $customerId, $body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customerId` | `?string` | Template, Required | - |
| `body` | [AddIncrementCreditLedgerEntryRequestParams](../../doc/models/add-increment-credit-ledger-entry-request-params.md)\|[AddDecrementCreditLedgerEntryRequestParams](../../doc/models/add-decrement-credit-ledger-entry-request-params.md)\|[AddExpirationChangeCreditLedgerEntryRequestParams](../../doc/models/add-expiration-change-credit-ledger-entry-request-params.md)\|[AddVoidCreditLedgerEntryRequestParams](../../doc/models/add-void-credit-ledger-entry-request-params.md)\|[AddAmendmentCreditLedgerEntryRequestParams](../../doc/models/add-amendment-credit-ledger-entry-request-params.md) | Body, Required | - |

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `IncrementLedgerEntry|DecrementLedgerEntry|ExpirationChangeLedgerEntry|CreditBlockExpiryLedgerEntry|VoidLedgerEntry|VoidInitiatedLedgerEntry|AmendmentLedgerEntry`.

## Example Usage

```php
$customerId = 'customer_id8';

$body = AddIncrementCreditLedgerEntryRequestParamsBuilder::init(
    230.24
)->build();

$creditApi = $client->getCreditApi();
$apiResponse = $creditApi->createLedgerEntry(
    $customerId,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'IncrementLedgerEntry|DecrementLedgerEntry|ExpirationChangeLedgerEntry|CreditBlockExpiryLedgerEntry|VoidLedgerEntry|VoidInitiatedLedgerEntry|AmendmentLedgerEntry:';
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


# List-Top-Ups

```php
function listTopUps(?string $customerId, ?int $limit = 20, ?string $cursor = null): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customerId` | `?string` | Template, Required | - |
| `limit` | `?int` | Query, Optional | **Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` |
| `cursor` | `?string` | Query, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TopUps`](../../doc/models/top-ups.md).

## Example Usage

```php
$customerId = 'customer_id8';

$limit = 20;

$creditApi = $client->getCreditApi();
$apiResponse = $creditApi->listTopUps(
    $customerId,
    $limit
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TopUps:';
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


# Create-Top-Up

This endpoint allows you to create a new top-up for a specified customer's balance.
While this top-up is active, the customer's balance will added in increments of
the specified amount whenever the balance reaches the specified threshold.

If a top-up already exists for this customer in the same currency,
the existing top-up will be replaced.

```php
function createTopUp(?string $customerId, AddCreditTopUpRequestParams $body): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customerId` | `?string` | Template, Required | - |
| `body` | [`AddCreditTopUpRequestParams`](../../doc/models/add-credit-top-up-request-params.md) | Body, Required | - |

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TopUp`](../../doc/models/top-up.md).

## Example Usage

```php
$customerId = 'customer_id8';

$body = AddCreditTopUpRequestParamsBuilder::init(
    'currency6',
    'threshold4',
    'amount8',
    'per_unit_cost_basis4',
    NewTopUpInvoiceSettings2Builder::init(
        false,
        26
    )
        ->requireSuccessfulPayment(false)
        ->build()
)->build();

$creditApi = $client->getCreditApi();
$apiResponse = $creditApi->createTopUp(
    $customerId,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TopUp:';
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


# Delete-Top-Up

This deactivates the top-up and voids any invoices associated with pending credit blocks purchased through the top-up.

```php
function deleteTopUp(string $topUpId, ?string $customerId): ApiResponse
```

## Authentication

This endpoint requires [APIKeyAuth](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `topUpId` | `string` | Template, Required | - |
| `customerId` | `?string` | Template, Required | - |

## Response Type

**204**: No Content

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$topUpId = 'top_up_id4';

$customerId = 'customer_id8';

$creditApi = $client->getCreditApi();
$apiResponse = $creditApi->deleteTopUp(
    $topUpId,
    $customerId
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

