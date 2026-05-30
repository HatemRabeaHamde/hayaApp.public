# Social Commerce API Platform (Backend)

A Laravel 10 API backend for a social commerce mobile application. The platform powers user profiles, social content, chat, short videos, deal-based purchases, account verification subscriptions, live streaming, admin operations, and a merchant loyalty system with cashier/POS integrations.

This repository is the API backend. Clients are mobile apps, an admin dashboard, and external POS/cashier integrations.

> The repository name and some module identifiers have been kept generic in this public README. Internal documents, real merchant names, and integration credentials are not included.

## Role In This Codebase

This was an existing Laravel project. The work captured here was focused on extending, refactoring, and stabilizing selected backend areas while keeping the live API behavior compatible for existing users.

### Existing Platform Worked On Top Of

The project already included major domains such as:

- User auth, profiles, interests, stories, posts, short videos, follows, and notifications
- Chat and group messaging
- Deal-based commerce and account verification flows
- Admin dashboard APIs
- Live streaming and digital gifts modules
- An existing database structure and legacy/static payment placeholders

### New Features Added

- A complete Merchant Loyalty backend module
- Merchant point packages and merchant balance system
- Merchant cashier model with token-based authentication (Sanctum)
- Cashier integration APIs for external POS/cashier systems
- Customer lookup by phone with normalized phone handling (different international/local formats resolve to the same canonical form)
- Merchant invoice creation with DB-level duplicate-invoice protection
- Merchant balance logs with explicit change types (purchase credit, manual credit, invoice debit)
- A dedicated notification service for five distinct merchant events: low-balance crossing, balance depletion, package purchase confirmation, manual credit, and customer-earned-from-merchant
- Crossing-only low-balance notification logic (no spam: fires once when balance crosses below the threshold)
- In-app `notifications` table inserts alongside push notifications for every merchant event
- Merchant Portal APIs (mobile): profile, packages, package payment + confirm, purchases, balance logs, invoices, cashier CRUD
- Cashier Portal APIs (external POS): token login/logout, profile, customer lookup, invoice submission, invoice history
- Admin Merchant Loyalty APIs: package CRUD, merchant directory + details, manual credit injection, per-merchant invoices/balance-logs, global reports, loyalty settings
- Payment-gateway-backed flow for deals, verification, and merchant point packages (replaces static/manual payment status handling)
- Unified payment service with a shared pending-payment + confirm + idempotency pattern across all three payment types
- A webhook controller that acts as a server-side backup using the same crediting service methods to prevent double-credit
- Cached `points_per_riyal` setting (1h TTL) with automatic cache invalidation when settings change
- Verification order admin review lifecycle (approve/reject with reason and reviewer audit fields)
- Database migrations and seeders for the new merchant loyalty domain
- Postman collections split for internal testing, merchant mobile, admin dashboard, and cashier UI

### Existing Areas Improved Or Integrated With

- Improved parts of user auth/profile APIs while keeping existing response contracts stable.
- Worked across interests, stories, posts, short videos, follows, and notifications where compatibility updates were needed.
- Improved chat and group messaging behavior in selected areas without replacing the whole chat module.
- Reworked deal and verification payment flows from static payment status handling into a pending-payment + confirm flow.
- Added a `merchant` user type path without introducing a separate merchants table.
- Integrated merchant package payments into the existing payment model.
- Extended admin dashboard counts and reports with merchant loyalty metrics.
- Added fresh-database compatibility fixes for legacy migrations that failed on a clean install.
- Improved cashier auth direction by using token-based authentication instead of raw API tokens.
- Added localized response messages for the new merchant loyalty flows.
- Kept new APIs under `/api/v1` to avoid breaking older live endpoints.
- Prepared API contracts so frontend/mobile teams can integrate without guessing request shapes.
- Fixed post/reel analytics comment count to match the post view (top-level comments only, excluding replies).
- Made post share count increment on every share instead of one-per-user (dropped the `post_shares` composite unique index and switched to per-share inserts; points/notification still fire once per user).

### Ownership Note

The clean layered code snapshots below are mainly from the Merchant Loyalty and Cashier Integration work added during this engagement. Older modules in the repository may follow different historical patterns because they existed before these changes.

## What Reviewers Should Notice

- Large production-style Laravel API with 400+ registered routes.
- Layered feature architecture for newer modules: Controller → Form Request → Service → Repository → Model → Resource.
- Multiple authentication contexts: user/admin token-based auth, and a separate scoped token model for cashier integrations.
- Real-time chat and WebSocket infrastructure with token authentication and channel authorization.
- Payment-oriented flows with pending payment records, gateway order IDs, idempotent processing patterns, and webhook support.
- Merchant loyalty domain added as a clean, isolated module rather than scattered controller logic.
- API contracts and Postman collections prepared for mobile, admin dashboard, and cashier UI teams.
- Feature tests for chat, live streaming, payments, and merchant loyalty.

## Tech Stack

- PHP 8.1+
- Laravel 10
- MySQL
- Token-based API authentication
- Laravel Sanctum for the cashier integration tokens
- Push notifications via a Firebase-compatible channel
- Laravel Telescope for development observability
- Vite, Axios, Laravel Echo, and WebSocket tooling
- PHPUnit feature tests

## Core Domains

### Social Platform

- User registration, OTP login, profile management, interests, privacy settings
- Stories, posts, short videos, hashtags, mentions, likes, comments, saves, reports
- Follow, block, notifications, and user relationship APIs

### Chat And Realtime

- One-to-one and group chat
- Message attachments, contacts, stars, pins, archive, mute, delete states
- Typing/subscription handlers in the WebSocket v2 module
- Token-based realtime authentication and channel authorization

### Commerce And Payments

- Deal-based purchases and order tracking
- Payment records and webhook handling
- Verification subscription requests and admin review lifecycle

### Merchant Loyalty

The merchant loyalty module lets merchants buy point packages, create cashiers, and allow cashier/POS systems to submit customer invoices that award points to the customer.

Key capabilities:

- Merchant point packages
- Merchant loyalty account balance
- Cashier login/logout with scoped tokens
- Customer lookup by normalized phone number
- Invoice creation with DB locks and duplicate protection
- Balance logs and reports
- Low-balance/depleted-balance notification hooks
- Admin package, merchant, reports, and settings APIs

## Architecture Snapshot

```mermaid
flowchart LR
    Client["Mobile / Admin / Cashier UI"] --> Route["Laravel API Routes"]
    Route --> Controller["Controller"]
    Controller --> Request["Form Request Validation"]
    Controller --> Service["Service Layer"]
    Service --> Repository["Repository Layer"]
    Repository --> Model["Eloquent Models"]
    Service --> Resource["API Resources"]
    Service --> Notification["Push / In-app Notifications"]
    Service --> Payment["Payment Services"]
```

## Merchant Loyalty Structure

```text
app/
  Http/
    Controllers/Api/V1/MerchantLoyalty/
      AdminMerchantLoyaltyController.php
      CashierAuthController.php
      CashierPortalController.php
      MerchantPortalController.php
    Middleware/
      AuthenticateCashier.php
      EnsureCashierAndMerchantAreActive.php
      EnsureUserIsMerchant.php
    Requests/MerchantLoyalty/
    Resources/MerchantLoyalty/
  Repositories/MerchantLoyalty/
  Services/MerchantLoyalty/
    AdminMerchantLoyaltyService.php
    CashierPortalService.php
    MerchantPortalService.php
    MerchantPackagePaymentService.php
    MerchantLoyaltyNotificationService.php
  Models/
    MerchantBalanceLog.php
    MerchantCashier.php
    MerchantInvoice.php
    MerchantLoyaltyAccount.php
    MerchantPackagePurchase.php
    MerchantPointPackage.php
```

## What Changed Compared To The Existing Code

The older parts of the project are broad and feature-rich, but some areas are controller-heavy because they were built before the newer module structure. The new merchant loyalty work uses a cleaner separation:

```text
Older areas:
Controller → Model/DB/helpers directly in several places

New merchant loyalty areas:
Controller → Form Request → Service → Repository → Model → API Resource
```

Practical differences in the new work:

- Controllers mainly receive requests and return responses.
- Validation lives in dedicated Form Request classes.
- Business rules live in services, especially invoice creation, balance checks, and notifications.
- Data fetching and persistence helpers are grouped in a repository.
- API response shaping is handled by Resources.
- Critical balance operations use DB transactions and row locks.
- Duplicate invoices use explicit domain exceptions and return `409 Conflict`.
- New routes are versioned and isolated from legacy routes.

## API Surfaces (Examples)

> Endpoints below are representative of the new surfaces added during this engagement. Internal/legacy endpoints are intentionally omitted from this public summary.

### Mobile Merchant APIs

```text
GET    /api/v1/merchant/profile
GET    /api/v1/merchant/packages
POST   /api/v1/merchant/packages/pay
GET    /api/v1/merchant/purchases
GET    /api/v1/merchant/balance/logs
GET    /api/v1/merchant/invoices
GET    /api/v1/merchant/cashiers
POST   /api/v1/merchant/cashiers
PUT    /api/v1/merchant/cashiers/{id}
DELETE /api/v1/merchant/cashiers/{id}
```

### Cashier Integration APIs

```text
POST /api/v1/cashier/login
GET  /api/v1/cashier/profile
GET  /api/v1/cashier/customers/lookup?phone=
POST /api/v1/cashier/invoices
GET  /api/v1/cashier/invoices
POST /api/v1/cashier/logout
```

### Deals (Buyer + Seller + Admin)

```text
# Buyer
POST /api/deals/pay
GET  /api/deals/my-orders/{orderId}
POST /api/deals/customer/deliveryConfirmation

# Seller
GET  /api/deals/seller
POST /api/deals/seller/changeOrderStatus
POST /api/deals/seller/updateDealStatus
GET  /api/deals/{id}/orders

# Admin
GET  /api/admin/deals
GET  /api/admin/deals/{id}/orders
GET  /api/admin/deals/{id}/approve
POST /api/admin/deals/{id}/reject
```

Notes:

- A legacy order endpoint is retained but now returns `410 Gone` and redirects integrators to the new pay flow.
- The mobile app no longer confirms payments directly. After the SDK closes, the mobile polls `GET /api/payments/{order_id}/status` until the webhook flips the payment to `paid`.
- The Edfapay webhook is the only path that marks payments paid: it verifies the hash, then runs inside a DB transaction that creates the order, decrements available quantity, awards loyalty points to the buyer, and notifies the seller.
- The webhook is idempotent on `order_id` so retries from Edfapay (up to 3, 30 s apart) cannot double-credit.

### Verification Subscriptions

```text
# User
GET  /api/settings/verification-prices
POST /api/verification/pay
GET  /api/verification/status

# Admin
GET  /api/admin/verification-orders
POST /api/admin/verification-orders/{id}/approve
POST /api/admin/verification-orders/{id}/reject
```

Notes:

- The Edfapay webhook marks the payment `paid` and the verification order stays `pending_review`. Verified status is only granted after explicit admin approval.
- A dedicated migration introduces reviewer audit fields (reviewer id, reviewed-at timestamp, rejection reason, expiry date).

### Payment Gateway Shared Plumbing

```text
POST /api/edfapay/webhook                  # public, hash-verified — server-to-server
GET  /api/payments/{order_id}/status       # auth — mobile polls after SDK closes
```

The payment service exposes a single `confirm($orderId, $transactionId, $sdkResponse)` method used by every flow:

- Deal payments
- Verification payments
- Merchant point package purchases

The webhook controller verifies the Edfapay Checkout hash, asserts `result=SUCCESS && status=SETTLED`, then calls `confirm()` and dispatches the type-specific fulfilment handler. `DECLINED` flips the payment to `failed`; `CREDITVOID` with `status=REFUND` flips it to `refunded`; intermediate states (`PENDING`, `REDIRECT`, `3DS`) are ignored. Every handler is idempotent, so Edfapay retries cannot double-credit.

### Admin Merchant Loyalty APIs

```text
GET    /api/v1/admin/merchant/packages
POST   /api/v1/admin/merchant/packages
PUT    /api/v1/admin/merchant/packages/{package}
DELETE /api/v1/admin/merchant/packages/{package}
GET    /api/v1/admin/merchants
GET    /api/v1/admin/merchants/{merchant}
POST   /api/v1/admin/merchants/{merchant}/add-credit
GET    /api/v1/admin/merchants/{merchant}/invoices
GET    /api/v1/admin/merchants/{merchant}/balance-logs
GET    /api/v1/admin/merchant/purchases
GET    /api/v1/admin/merchant/invoices
GET    /api/v1/admin/settings/loyalty
PUT    /api/v1/admin/settings/loyalty
```

## Code Snapshots

### Thin Controller With Explicit Error Handling

```php
public function storeInvoice(StoreCashierInvoiceRequest $request): JsonResponse
{
    try {
        $invoice = $this->service->createInvoice(
            Auth::guard('cashier-api')->user(),
            $request->validated()
        );
    } catch (DuplicateMerchantInvoiceException) {
        return response()->json([
            'errorcode' => '1',
            'message' => __('messages.merchant_loyalty.invoices.duplicate'),
            'status' => 409,
            'data' => null,
        ], 409);
    }

    return response()->json([
        'errorcode' => '0',
        'message' => __('messages.merchant_loyalty.invoices.created'),
        'status' => 201,
        'data' => new MerchantInvoiceResource($invoice),
    ], 201);
}
```

### Transactional Business Logic With Row Locking

```php
$invoice = DB::transaction(function () use ($cashier, $customer, $data, $amount, $points, &$oldBalance) {
    $account = MerchantLoyaltyAccount::whereKey($cashier->merchant_loyalty_account_id)
        ->lockForUpdate()
        ->firstOrFail();

    if ($account->invoices()->where('invoice_number', $data['invoice_number'])->exists()) {
        throw new DuplicateMerchantInvoiceException();
    }

    if ($account->points_balance < $points) {
        throw new InsufficientMerchantBalanceException($points, $account->points_balance);
    }

    $oldBalance = $account->points_balance;
    $account->decrement('points_balance', $points);
    $account->refresh();

    return MerchantInvoice::create([
        'merchant_loyalty_account_id' => $account->id,
        'cashier_id' => $cashier->id,
        'user_id' => $customer->id,
        'invoice_number' => $data['invoice_number'],
        'amount' => $amount,
        'points_awarded' => $points,
    ]);
});
```

### Repository Keeps Data Access Isolated

```php
public function getOrCreateAccountForMerchant(User $merchant): MerchantLoyaltyAccount
{
    return MerchantLoyaltyAccount::firstOrCreate(
        ['user_id' => $merchant->id],
        [
            'points_balance' => 0,
            'low_balance_threshold' => (int) optional(Setting::first())->merchant_low_balance_threshold ?: 10000,
            'is_active' => true,
        ]
    );
}
```

### Form Request Keeps Validation Out Of Controllers

```php
public function rules(): array
{
    return [
        'phone' => ['required', 'string', 'max:50'],
        'invoice_number' => ['required', 'string', 'max:255'],
        'amount' => ['required', 'numeric', 'min:0.01'],
    ];
}
```

## Security And Reliability Highlights

- Token-protected user and admin route groups.
- Separate scoped token model for cashier sessions; tokens are stored hashed and the plain token is returned only once at login.
- Login replaces any previous cashier token (single active session) and logout deletes the current access token.
- Cashier access is scoped to one merchant loyalty account; middleware re-checks active flags and user type on every request.
- Invoice numbers are unique per merchant at the DB level.
- Duplicate invoices return `409 Conflict` and do not award points twice.
- Merchant balance updates use database transactions and row-level locks.
- Heavy/side-effect operations are separated into services and a dedicated notification class.
- Public cashier integration is intentionally limited to lookup and invoice submission.
- Customer lookup and login endpoints are rate-limited.
- Phone numbers are normalized server-side before lookup to prevent format mismatches from creating duplicate-looking accounts.
- Payment handling is centralized in one service. The Edfapay webhook is the only path that flips a payment to `paid`; the mobile app polls a read-only status endpoint after the SDK closes.
- The webhook verifies the Edfapay Checkout hash (`MD5(strtoupper(strrev(email) . password . trans_id . strrev(first6 . last4)))`) before any DB work and rejects unsigned requests.
- Fulfilment runs inside DB transactions with row locks, guarded by DB-level unique constraints so Edfapay retries cannot double-credit.

## Local Setup

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
```

Required environment variables (set in `.env`, never commit real values):

```text
APP_KEY
APP_URL
DB_CONNECTION
DB_HOST
DB_PORT
DB_DATABASE
DB_USERNAME
DB_PASSWORD
```

Additional credentials (payment gateway, push notifications, etc.) are documented privately and are not part of this repository.

## Running Tests

```bash
php artisan test
```

Focused areas with feature coverage:

```text
tests/Feature/Chat*
tests/Feature/LiveStream/
tests/Feature/Api/PaymentCallbackTest.php
tests/Feature/MerchantLoyalty/
```

## Useful Commands

```bash
php artisan route:list
php artisan migrate:fresh --seed
php artisan test --filter=MerchantLoyalty
npm run build
```

## Engineering Notes

- Keep new API versions under `/api/v1`.
- Keep controllers thin and push business rules into services.
- Use Form Requests for input validation.
- Use API Resources for response transformation.
- Avoid changing existing response shapes for live clients unless a versioned endpoint is introduced.
- Keep external integration APIs minimal and scoped to the actor that needs them.
