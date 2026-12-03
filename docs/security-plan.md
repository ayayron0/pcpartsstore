# Security policy — implemented Build 3 behavior

- Visitors may read parts/brands and register customer accounts.
- Login uses PHP sessions and password_verify; registration stores password hashes.
- Login regenerates the session ID and issues a fresh CSRF token. Cookies use HttpOnly,
  SameSite=Lax and the /pcpartsstore path, with Secure enabled when HTTPS is detected.
- Parts/brands writes require admin permission and the matching session CSRF token.
- Listing/deleting users requires admin permission. Customers may read/update their
  own profile, limited to first_name, last_name and email; role changes are rejected.
- Customers see/create their own orders; admins may read all orders and change status.
  Creation takes ownership and prices from the server, using a transaction and
  per-user checkout key to prevent duplicate orders.
- Customers may delete their own empty orders; admins may delete any empty order.
  Orders with items cannot be deleted and return 409. This states actual code policy.
- Protected mutations require X-CSRF-Token; missing authentication returns 401 and
  permission/CSRF failures return 403. Public registration/login are separate flows.
- Logout destroys the session. Request logs record request ID, method, path, status
  and duration without request bodies, cookies, passwords or CSRF tokens.

See QA-Build-3-Report.md for actual verified results, limitations and environment.
Cross-origin/deployment configuration still needs validation on the deployed server.
