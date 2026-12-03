# DoubleBolt — Final Build QA

**Core API checks passed. Live currency conversion timed out during the collection
run and succeeded during the subsequent recovery check.**

| Check | Actual result |
| --- | --- |
| API collection | 110 requests; 405 of 407 assertions passed |
| Remaining assertions | Two checks on one live currency request received safe 502 instead of 200 |
| Database and failure checks | 20/20 passed |
| Live conversion recovery | 200; real Frankfurter response recorded |
| Concurrency | Independent sessions returned 201 and 200 for the same order; one order/item set in the database |
| Rollback | Unavailable item returned 409; zero failed-key orders and zero orphan items |
| Database lock timeout | 503 with Retry-After: 1; rollback confirmed; retry succeeded after lock release |

## Evidence

- **[Open the visual results](qa/results.html)** — download/open this HTML file in a browser.
- [All requests and assertions](qa/results.json) — actual redacted execution data,
  supplemental responses and database query results.
- [Request summary spreadsheet](qa/requests.csv).
- [Postman collection](postman/DoubleBolt.postman_collection.json) and
  [local environment](postman/DoubleBolt.local.postman_environment.json).

## Required QA cases

| Case | Observation | Result |
| --- | --- | --- |
| T01 Existing part | 200; name and CAD price matched the queried database row | PASS |
| T02 Missing part | 404 with a safe JSON error | PASS |
| T03 Populated collection | 200 with array data, bounded page size and pagination metadata | PASS |
| T04 Empty collection | 200, empty data array and zero matching items | PASS |
| T05 Invalid query | Unsupported sort returned 400 | PASS |
| T06 Authentication | Anonymous order request returned 401 | PASS |
| T07 Ownership | Another customer's profile/order returned 403; forbidden update preserved the row | PASS |
| T08 Role and CSRF | Customer write and admin-without-CSRF returned 403 without mutation; valid admin write succeeded | PASS |

## Other verified behavior

Registration, duplicate-email handling, login/session/logout, admin CRUD, JSON
406/415/400/422 responses, valid-brand references, foreign-key-protected deletion,
checkout quantity/owner/price validation, identical retries, changed-cart conflicts,
saved purchase prices, order status permissions and password hash storage passed.
Controlled connection failure, malformed rate data, negative rates, HTTP 429 and
upstream delay returned safe 502 responses. Test-only upstream settings were restored.
The API contract covers 26 operations; all were exercised by the collection.

## Execution record and limits

- Collection executed from **2026-12-03T03:34:23.052000+00:00** to **2026-12-03T03:34:30.269000+00:00**.
- December 2, 2026 in America/Toronto; timestamps above use UTC.
- Runner: **Newman 6.2.3**, executing a Postman collection.
- Environment: **Debian 13, PHP 8.4.27, MariaDB 11.8.9**, PHP development server with
  four workers. This was an isolated database initialized from the project seed.
- Assessed application commit: `dfcf55b69aac5a7cab68ec54c93964f40cf303d1` (same API source as the tested copy; later commits add documentation).
- Original source base: `07606c8b2038426b2be125b390396d7678dcfd14`.
- Assessed controller SHA-256: `81f346fdec4915f27b5176496395732b3de7ca2aea9f05b1f8afc2282f45b713`.
- Session cookies, CSRF values and passwords are redacted from shared results.
  The published Postman environment has blank password fields; enter credentials locally.

This report records API/database tests; it does not claim a fresh Windows/Wampoon,
browser/mobile UI or deployed-server test. Deliberate lock-timeout testing passed;
a deliberate deadlock was not injected. The external live service remains a dependency
and should be checked on the classroom connection. Testing-only client pages are
outside the storefront release scope. No all-green claim is made for the two
live-conversion assertions in the collection run.
