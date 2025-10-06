# NeuroNation — QA API Challenge (Postman Collection) #

Author: Nataliia Kravchenko
Version: v1
Scope
Validate the simulated Firebase API, cover all endpoints with positive/negative checks, and document defects that affect quality and security.
Base URL: https://us-central1-nn-api-challenge.cloudfunctions.net/api
Included files:
- `NeuroNation_QA_API_Challenge_NK_v1.postman_collection.json`
- `NN_API_Challenge_Env_v1.postman_environment.json`

Tokens are stored only in Current values of the environment (not exported).

---

### How to run (short)
1.  Select environment `NN_API_Challenge_Env`.
2.  Run in order:
    *   Products → `GET /products` (seeds `productId`/`price` vars).
    *   Auth (User A): `POST /register` → `POST /login` (gets `tokenA`).
    *   Auth (User B): `POST /register` → `POST /login` (gets `tokenB`).
    *   Products (search & id): `exact + wrong-case`, `details by id`, `wrong id`.
    *   Orders: `create (1 & 2 items)`, `negatives (no token, empty list, non-existent id)`, `list`, `get own`, `access control with user B`.
3.  (Optionally) run the whole collection via Collection Runner.

---

### Endpoints covered
*   **Products:**
    *   `GET /products`
    *   `GET /products?name=`
    *   `GET /products/:id`
*   **Auth:**
    *   `POST /register`
    *   `POST /login`
*   **Orders:**
    *   `POST /orders`
    *   `GET /orders`
    *   `GET /orders/:id`

---

### What is validated
#### Products
*   Each item has `id`, `name`, `price`, `stock`; `IDs` are unique.
*   `stock ≥ 0`.
*   Search is `exact & case-sensitive`.
*   `/products/:id` matches list data; if `isDetailed=true` → has `description`.
*   `Wrong product id` → `404 (expected)`.

#### Auth
*   Register requires `valid email` and `non-empty password`; `duplicate email rejected`.
*   Login returns a `token` for `valid credentials`; `wrong/empty/null/whitespace password` → `401 (expected)`.

#### Orders
*   Requires `Authorization: Bearer <token>`.
*   `total = sum of selected product prices`; supports `multiple items`.
*   Negative cases: `no token (401)`, `empty list (expected 4xx)`, `non-existent product id (expected 400/404)`.
*   Access control: `user B must not read user A’s order`.

---

### Key findings (essentials)

#### Critical Security Vulnerabilities
These issues represent severe security flaws that could lead to unauthorized access, account compromise, or significant data breaches.

*   **Authentication Bypass - Registration without Password (BUG-002, BUG-005):** The API allows user registration **without providing a password field at all** or by setting `password: null`. This completely bypasses password validation and integrity, enabling the creation of accounts with no (or an undefined) password, making them extremely vulnerable.
*   **Authentication Bypass - Login with Invalid Credentials (BUG-004, BUG-006, BUG-008, BUG-009):** The API issues an authentication token (returns 200 OK) for `POST /login` requests even when the password field is **empty, null, whitespace-only, or incorrect**. This is a severe improper authentication (CWE-287) and weak password requirement (CWE-521) vulnerability, allowing unauthorized access to user accounts.

#### High Impact Issues
These issues can lead to data integrity problems, further security risks, or significant operational disruptions.

*   **Order Integrity - Accepts Non-Existent Product IDs (BUG-010):** `POST /orders` successfully creates an order even when the `products` list contains IDs that do not exist in the product catalog. This results in an order with a `total: 0` and references to non-existent items, leading to unreliable inventory, reporting, and potential downstream system failures.
*   **Registration Validation Bypass - Weak Password & Email Policies (BUG-003, BUG-007, BUG-011):** The `POST /register` endpoint accepts **empty or whitespace-only passwords**, and also allows registration with an **invalid email format**. While less severe than missing a password field entirely, these still bypass fundamental validation, allowing creation of weak accounts and malformed user data.

#### Medium Impact Issues
These are significant data quality or potential requirement gaps that should be addressed.

*   **Catalog Data Quality - Negative Stock (BUG-001):** The `GET /products` endpoint returns product items with a `stock` value less than zero. This indicates a data integrity issue within the product catalog, which can negatively impact inventory management, sales logic, and reporting.
*   **Order Creation - Accepts Empty Product List (FINDING-001 - Requirement Gap):** The `POST /orders` endpoint accepts an empty `products` array, creating an "empty" order. This is flagged as a potential requirement gap, as an empty order might not align with business logic and could complicate reporting or user experience. Recommendation: Clarify if empty orders are intended; if not, reject with a 400/422 status.

---

### Known Findings

#### BUG-001 — Products list contains item(s) with negative stock
*   **Endpoint:** `GET /products`
*   **Payload:** —
*   **Expected:** Each product has `id`, `name`, `price`, `stock`, and `stock ≥ 0`.
*   **Actual:** At least one product has `stock < 0` (e.g., `{ id: 3, name: "Mouse", stock: -1 }`).
*   **Impact:** Medium — data integrity issue; can break inventory logic and reporting.
*   **Evidence:** Saved Example `BUG-001_negative_stock`; failing Postman test “No negative stock”.

#### BUG-002 — Register accepts missing password
*   **Endpoint:** `POST /register`
*   **Payload:** `{ "email": "neg.missingpass+@example.com" }` (no `_password_` field)
*   **Expected:** `400/422` with a validation error; user must **NOT** be created.
*   **Actual:** `201 Created` with message "User registered".
*   **Impact:** Critical — password validation can be bypassed.
*   **Evidence:** Saved Example `BUG-002_register_missing_password_201` + failing Postman test.

#### BUG-003 — Register accepts empty password
*   **Endpoint:** `POST /register`
*   **Payload:** `{ "email": "neg.empty.pass+@example.com", "password": "" }`
*   **Expected:** `400/422`; user must **NOT** be created.
*   **Actual:** `201 Created`.
*   **Impact:** High — password validation bypass.
*   **Evidence:** Saved Example `BUG-003_register_empty_password_201` + failing Postman test.

#### BUG-004 — Login succeeds with empty password
*   **Endpoint:** `POST /login`
*   **Payload:** `{ "email": "<registered_email>", "password": "" }`
*   **Expected:** `401 Unauthorized`, no token.
*   **Actual:** `200 OK` and token is issued.
*   **Impact:** Critical — improper authentication (CWE-287), weak password requirements (CWE-521).
*   **Evidence:** Saved Example `BUG-004_login_empty_password_200` + failing Postman test.

#### BUG-005 — Register accepts password: null
*   **Endpoint:** `POST /register`
*   **Payload:** `{ "email": "neg.null.pass+@example.com", "password": null }`
*   **Expected:** `400/422` (invalid value), user not created.
*   **Actual:** `201 Created`.
*   **Impact:** Critical — password validation bypass for non-string values.
*   **Evidence:** Example `BUG-005_register_password_null_201`.

#### BUG-006 — Login succeeds with password: null
*   **Endpoint:** `POST /login`
*   **Payload:** `{ "email": "<registered_email>", "password": null }`
*   **Expected:** `401 Unauthorized`, no token.
*   **Actual:** `200 OK`, token issued.
*   **Impact:** Critical — improper authentication (CWE-287).
*   **Evidence:** Example `BUG-006_login_password_null_200`; token captured as `{{tokenNegNull}}`.

#### BUG-007 — Register accepts whitespace-only password
*   **Endpoint:** `POST /register`
*   **Payload:** `{ "email": "neg.space.pass+@example.com", "password": " " }`
*   **Expected:** `400/422` (after trimming); user not created.
*   **Actual:** `201 Created`.
*   **Impact:** High — validation bypass for empty (trimmed) passwords.
*   **Evidence:** Example `BUG-007_register_password_spaces_201`.

#### BUG-008 — Login succeeds with whitespace-only password
*   **Endpoint:** `POST /login`
*   **Payload:** `{ "email": "<registered_email>", "password": " " }`
*   **Expected:** `401 Unauthorized`, no token.
*   **Actual:** `200 OK`, token issued.
*   **Impact:** Critical — authentication accepts effectively empty passwords (CWE-287 / CWE-521).
*   **Evidence:** Example `BUG-008_login_password_spaces_200`; token captured as `{{tokenNegSpace}}`.
*   **(Optional impact check):** `GET /orders` with `Bearer {{tokenNegSpace}}` returns `200`.

#### BUG-009 — Login succeeds with wrong password
*   **Endpoint:** `POST /login`
*   **Payload:** `{ "email": "<registered_email>", "password": "WrongPassword!" }`
*   **Expected:** `401 Unauthorized`, no token.
*   **Actual:** `200 OK`, token issued.
*   **Impact:** Critical — authentication accepts incorrect credentials (CWE-287).
*   **Evidence:** Example `BUG-009_login_wrong_password_200`; token captured as `{{tokenWrongPwd}}`.

#### BUG-010 — Order accepts non-existent product IDs
*   **Endpoint:** `POST /orders`
*   **Payload:** `{ "products": [99999999] }`
*   **Expected:** `400/404` (unknown product); order must not be created.
*   **Actual:** `200 OK`. API echoes the unknown ID in `products` and returns `total: 0` (e.g. `{ "products": [99999999], "total": 0 }`).
*   **Impact:** High — data integrity issue: orders can reference items that do not exist; downstream analytics/inventory become unreliable.
*   **Evidence:** Example `BUG-010_orders_nonexistent_product_200`; Postman logs show requested ID not present in catalog (`allProductIds`) but accepted.

#### BUG-011 — Register accepts invalid email format
*   **Endpoint:** `POST /register`
*   **Payload:** `{ "email": "not-an-email", "password": "" }`
*   **Expected:** `400/422` (invalid email); user must not be created.
*   **Actual:** `201 Created` with `{"message":"User registered"}`.
*   **Impact:** High — registration validation bypass; clients can create accounts with malformed emails.
*   **Evidence:** Example `BUG-011_register_invalid_email_201`.

#### FINDING-001 — Order accepts empty product list (requirement gap)
*   **Endpoint:** `POST /orders`
*   **Payload:** `{ "products": [] }`
*   **Expected (business):** `400/422` validation error; order should not be created.
*   **Actual:** `200 OK` with `{ id, user, products: [], total: 0 }`.
*   **Impact:** Medium — allows for “empty” orders; risks for reporting/analytics and UX.
*   **Evidence:** Example `FINDING-001_orders_empty_products_200`.
*   **Recommendation:** Clarify requirements. If empty order is not provided, add validation (reject with `400/422`).