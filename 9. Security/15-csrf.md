# Cross-Site Request Forgery (CSRF)

## 1. Definition

CSRF tricks an authenticated user's browser into sending an unwanted state-changing request to a trusted site. It works when the browser automatically attaches credentials such as cookies.

## 2. Attack Example

```mermaid
sequenceDiagram
    participant U as User browser
    participant E as Evil site
    participant B as Bank
    U->>B: Login; browser stores session cookie
    U->>E: Visit attacker page
    E-->>U: Hidden form to bank transfer endpoint
    U->>B: Forged request + automatic cookie
    B-->>U: Transfer if no CSRF validation
```

The bank sees a valid session but no proof that its own application initiated the action.

## 3. Preconditions

- Browser automatically sends usable credential
- Attacker can cause cross-site request
- Endpoint changes state or exposes sensitive action
- Server lacks origin/intention validation

CSRF usually does not require reading the response.

## 4. Synchronizer Token

For server-side sessions:

- Generate unpredictable token tied to session.
- Embed in same-origin form/page or expose through safe endpoint.
- Submit in body/custom header on state changes.
- Server compares with session value.

Do not place token in URL/logs. Token need not be secret from the user, but attacker origin must not obtain it.

## 5. Signed Double-Submit Cookie

For stateless designs, send a cookie plus request value/header and validate an HMAC binding to session/user context.

A naive unsigned equality cookie can be vulnerable to cookie injection. Use a vetted framework pattern.

## 6. SameSite Cookies

- `Strict`: strongest cross-site restriction, may break legitimate navigation/federation.
- `Lax`: sends in some top-level safe navigations; useful default.
- `None`: requires `Secure` and permits cross-site use.

SameSite is defense in depth. Subdomains, browser compatibility, required cross-site flows, and unsafe GET handlers affect whether it is sufficient.

## 7. Origin and Fetch Metadata

Validate `Origin` (or carefully `Referer`) for state-changing requests and use Fetch Metadata headers to reject unexpected cross-site contexts where supported.

Maintain exact trusted-origin allowlist. Do not use substring or reflect arbitrary origins.

## 8. Custom Headers and CORS

JSON/AJAX clients can send a custom CSRF header; browsers preflight non-simple cross-origin requests. Server must configure CORS to only trusted origins and require the header.

CORS is not access control for nonbrowser clients and misconfiguration can defeat this defense.

## 9. Safe HTTP Methods

`GET`, `HEAD`, and `OPTIONS` must not change state. Crawlers, links, prefetch, and SameSite Lax can trigger them.

Use POST/PUT/PATCH/DELETE plus CSRF validation for state changes.

## 10. Bearer Authorization Header

If a token is manually attached in an `Authorization` header and not automatically sent cross-site, classic CSRF risk is reduced. But token storage may increase XSS exposure and CORS/client-side CSRF still matters.

Choose protections from the actual credential transport, not the word "JWT."

## 11. XSS Relationship

XSS can often read CSRF tokens or issue same-origin authenticated requests, defeating CSRF defenses. Prevent XSS separately.

CSRF tokens remain important because they stop cross-site attackers without same-origin script execution.

## 12. Login CSRF

An attacker can log victim into attacker's account, causing victim actions/data to attach to attacker account. Bind login/OAuth response to initiating browser transaction using CSRF token/`state` and rotate session after login.

## 13. Sensitive Actions

For money transfer, password/email/MFA changes, require CSRF validation plus recent/step-up authentication and transaction confirmation. CSRF token proves request origin context, not current user intent for a high-risk transaction.

## 14. Node.js Concept

```js
app.post("/account/email", requireSession, requireCsrfToken, async (req, res) => {
  await requireRecentAuthentication(req.session);
  await changeEmail(req.session.userId, req.body.email);
  res.sendStatus(204);
});
```

Use maintained framework middleware, secure cookie flags, strict CORS/origin policy, and safe methods.

## 15. Observability and Testing

Log denial reason, origin/site context, endpoint, session reference, and request ID without token. Test missing/wrong/replayed token, cross-origin form, SameSite modes, subdomains, OAuth/login, CORS credentials, content types, state-changing GET, and XSS assumptions.

## 16. Advantages of Defenses

- Proves request came through expected application context
- SameSite/origin/token layers reduce browser credential abuse
- Framework middleware is broadly available

## 17. Limitations and New Problems

- Cross-site business flows need exceptions
- Token lifecycle/multi-tab/session complexity
- XSS can bypass
- CORS/origin/cookie misconfiguration
- Client-side CSRF through attacker-controlled URLs

## 18. Common Mistakes

- State change on GET
- SameSite as universal sole defense
- Token in URL
- Check only token existence
- Naive unsigned double-submit
- `Access-Control-Allow-Origin: *` with flawed credential design
- Exempting JSON without content-type/header enforcement
- Believing HttpOnly prevents CSRF

## 19. Design Checklist

- Which credentials are automatically sent?
- Which endpoints change state?
- Is framework synchronizer/signed double-submit used?
- What SameSite/cookie scope is required?
- Are Origin/Fetch Metadata/custom-header controls applied?
- Is CORS exact and minimal?
- Are safe methods truly safe?
- Do OAuth/login and high-risk actions have binding/step-up?
- Is XSS independently mitigated?

## 20. Interview Summary

CSRF abuses automatically attached browser credentials to perform unwanted actions. Protect every state-changing endpoint using framework CSRF tokens or a signed double-submit pattern, secure SameSite cookies, exact origin/Fetch Metadata/custom-header checks, strict CORS, and safe HTTP methods. HttpOnly does not stop CSRF, and XSS can bypass most CSRF controls. Sensitive operations also need recent authentication and explicit business confirmation.

## 21. Popular Interview Questions

### 1. What is CSRF?

Expected answer points:

- Cross-site page causes victim browser to send authenticated unwanted action.
- Relies on automatic credentials and missing intention/origin proof.

### 2. Why cookies create CSRF risk?

Expected answer points:

- Browser automatically attaches eligible cookies.
- Server sees valid session regardless of initiating site.

### 3. Synchronizer token?

Expected answer points:

- Unpredictable session-bound token submitted separately and validated.
- Attacker site cannot read it under same-origin policy.

### 4. What is double-submit?

Expected answer points:

- Token in cookie and request value/header compared.
- Prefer signed session-bound version; naive cookie injection risk.

### 5. Is SameSite enough?

Expected answer points:

- Strong defense but flow/subdomain/browser/safe-method conditions matter.
- Combine with token/origin defenses for general apps.

### 6. Does HttpOnly stop CSRF?

Expected answer points:

- No; it blocks script reading cookie, browser still sends it.
- Use CSRF-specific controls.

### 7. JWT prevents CSRF?

Expected answer points:

- Token format irrelevant; cookie-carried JWT is automatic and exposed to CSRF.
- Authorization-header token reduces classic CSRF but affects XSS/storage.

### 8. Why no state changes on GET?

Expected answer points:

- Links/prefetch/crawlers/cross-site top navigation can trigger GET.
- Safe methods must be read-only.

### 9. CSRF vs XSS?

Expected answer points:

- CSRF forges cross-site request; XSS executes script in trusted origin.
- XSS can defeat CSRF controls; mitigate both.

### 10. How secure OAuth login from CSRF?

Expected answer points:

- Unpredictable transaction-bound `state`, exact redirect, PKCE/nonce as applicable.
- Rotate/bind resulting session.
