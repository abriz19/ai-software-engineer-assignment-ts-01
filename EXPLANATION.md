# 1. What was the bug?  

The `HttpClient.request` method failed to refresh or use tokens that were not `OAuth2Token` instances (e.g. plain objects), so API calls were sent without auth:

```ts
if (
  !this.oauth2Token ||
  (this.oauth2Token instanceof OAuth2Token && this.oauth2Token.expired)
) {
  this.refreshOAuth2();
}
```

---

# 2. Why did it happen?  

The logic combined a truthiness check with `instanceof OAuth2Token`.  
Plain object tokens are truthy but not `OAuth2Token` instances, so they skipped both the `expired` check and the refresh path.  
Later, the header was only set when `this.oauth2Token instanceof OAuth2Token`, so these “restored” tokens produced requests with no `Authorization` header.

---

# 3. Why does your fix actually solve it?  

I changed the condition to treat **any non-`OAuth2Token` or expired token** as needing refresh:

```ts
if (
  !(this.oauth2Token instanceof OAuth2Token) ||
  this.oauth2Token.expired
) {
  this.refreshOAuth2();
}
```

Now:
- `null`, plain objects, or other non-`OAuth2Token` values → always refreshed.
- Valid, non-expired `OAuth2Token` → reused without extra work.
After refresh, `oauth2Token` is guaranteed to be a live `OAuth2Token`, so the existing header-setting logic works unchanged.

---

# 4. What’s one realistic case / edge case your tests still don’t cover?  

We do not cover the scenario where callers pass **custom headers** along with a valid token, e.g.:

- Ensuring `Authorization` is added while preserving existing headers (`X-Trace-Id`, `Content-Type`).
- Verifying that mutations to the provided headers object are acceptable (or explicitly documented) in shared or reused header objects.

