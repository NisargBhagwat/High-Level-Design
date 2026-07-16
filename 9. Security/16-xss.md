# Cross-Site Scripting (XSS)

## 1. Definition

XSS occurs when untrusted data is interpreted as executable browser content in a trusted origin. Attackers can act as the user, read accessible data, alter the page, or capture input.

## 2. Types

- **Stored:** payload saved and served to many users
- **Reflected:** request data immediately returned in response
- **DOM-based:** client JavaScript sends untrusted source into dangerous DOM sink

The core issue is data crossing into an executable context without correct encoding/sanitization.

## 3. Attack Example

```mermaid
flowchart LR
    A["Attacker submits malicious comment"] --> D["Database stores input"]
    D --> P["Victim opens page"]
    P --> B["Browser interprets input as script/HTML"]
    B --> X["Authenticated actions/data theft"]
```

## 4. Output Encoding

Encode at the output sink for its context:

- HTML text
- HTML attribute
- JavaScript string
- CSS
- URL component

One generic escape function is not safe for every context. Prefer framework auto-escaping and avoid constructing executable contexts.

## 5. Safe Framework Usage

Modern templates/components escape text by default. Risks return through escape hatches such as raw HTML APIs, unsafe template functions, direct DOM sinks, and unvalidated `javascript:`/dangerous URLs.

Code review should focus on these bypasses.

## 6. HTML Sanitization

When users are allowed rich HTML, encoding would display tags rather than render them. Use a maintained allowlist HTML sanitizer and keep it updated.

Do not write regex sanitizer. Sanitize after transformations and avoid mutating sanitized output with unsafe libraries.

## 7. DOM Sources and Sinks

Dangerous sources include URL/query/hash, `postMessage`, storage, and API data. Dangerous sinks include `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, dynamic script/eval.

Prefer `textContent`, safe DOM property assignment, and validated URL APIs.

## 8. Content Security Policy

CSP restricts script sources/execution and can limit impact. Strong nonce/hash-based policy avoids broad `unsafe-inline`; reporting helps discover violations.

CSP is defense in depth, not replacement for encoding/sanitization. Weak allowlists, unsafe-inline/eval, JSONP, and compromised trusted script can bypass it.

## 9. Cookies and Tokens

HttpOnly cookies reduce direct token read but XSS can still issue authenticated requests and read page/API data. Tokens in web storage are directly readable by injected script.

Prevent XSS; also use Secure/HttpOnly/SameSite, short sessions, reauthentication, and least privilege.

## 10. URL Handling

Allowlist schemes such as `https:` where links are accepted. Reject `javascript:` and dangerous `data:` contexts. Parse URLs with platform APIs and constrain host/path where redirect/fetch behavior matters.

## 11. Third-Party Scripts

Third-party script executes with page origin privileges. Minimize vendors, pin/review dependencies, use subresource integrity where suitable, CSP, isolation/sandboxed iframes, and rapid removal capability.

## 12. Stored Content and APIs

Store original data when business needs it; encode at each output context. Sanitized rich HTML can be stored with sanitizer version and re-sanitized on policy/library upgrade.

API JSON is not automatically safe if frontend inserts values into HTML.

## 13. Node/Frontend Example

Unsafe:

```js
element.innerHTML = comment.text;
```

Safe plain text:

```js
element.textContent = comment.text;
```

For rich HTML, pass through a vetted sanitizer configured with a minimal allowlist.

## 14. Security Headers

Use CSP, correct `Content-Type`, `X-Content-Type-Options: nosniff`, frame controls (`frame-ancestors`), and other browser policy as defense in depth. Headers do not fix unsafe output construction.

## 15. Observability and Testing

Inventory raw HTML/DOM sinks, scan dependencies/templates, collect CSP reports carefully, and monitor suspicious payloads without rendering them in log viewers.

Test every context with encoded variants, stored/reflected/DOM paths, sanitizer bypass corpus, URL schemes, SVG/Markdown/rich text, third-party scripts, CSP, and admin/log dashboards.

## 16. Advantages of Defenses

- Framework encoding prevents broad classes by default
- Sanitization permits constrained rich content
- CSP limits impact and provides telemetry
- HttpOnly reduces direct credential theft

## 17. Limitations and New Problems

- Context-dependent rules
- Rich content/sanitizer complexity
- Client-side dataflow and dependencies
- CSP rollout/compatibility
- XSS can act without stealing cookie

## 18. Common Mistakes

- Input filtering instead of contextual output encoding
- Regex HTML sanitizer
- `innerHTML` for text
- CSP as sole defense
- `unsafe-inline` broad policy
- Trusting API/database data
- HttpOnly considered complete XSS mitigation
- Sanitizing then unsafe mutation

## 19. Design Checklist

- Where does untrusted data enter and reach browser sinks?
- Does framework auto-escape every output context?
- Are raw HTML/eval/DOM escape hatches inventoried?
- Is rich HTML sanitized by maintained allowlist?
- Are URLs/schemes validated?
- Is strong CSP/reporting deployed?
- Are third-party scripts minimized/isolated?
- Are cookies/tokens and sensitive actions hardened?
- Are logs/admin consoles safe from stored XSS?

## 20. Interview Summary

XSS is untrusted data executed in a trusted browser origin. Prevent it with framework auto-escaping and context-specific output encoding, safe DOM APIs, maintained allowlist sanitization only for permitted rich HTML, strict URL handling, and strong CSP as defense in depth. HttpOnly reduces token theft but XSS can still act as the user. Treat stored/API/third-party data as untrusted and test stored, reflected, and DOM flows.

## 21. Popular Interview Questions

### 1. Types of XSS?

Expected answer points:

- Stored, reflected, DOM-based.
- All involve untrusted data reaching executable context.

### 2. Primary XSS defense?

Expected answer points:

- Context-specific output encoding/framework auto-escaping.
- Avoid dangerous sinks.

### 3. Encoding vs sanitization?

Expected answer points:

- Encoding renders data as text; sanitization permits constrained HTML.
- Use maintained allowlist sanitizer for rich content.

### 4. Why context matters?

Expected answer points:

- HTML, attribute, JS, CSS, URL parsers have different escaping rules.
- One escape function cannot cover all.

### 5. What is DOM XSS?

Expected answer points:

- Client JS moves attacker-controlled source into dangerous DOM sink.
- Prefer textContent/safe APIs and validate URLs/messages.

### 6. Does CSP prevent XSS?

Expected answer points:

- Limits execution/impact and provides reports.
- Defense in depth; unsafe output and weak policies remain vulnerable.

### 7. Does HttpOnly solve XSS?

Expected answer points:

- Stops normal JS reading cookie, not authenticated actions/data access.
- Prevent injection and use least privilege/step-up.

### 8. Why not regex sanitize HTML?

Expected answer points:

- HTML parsing/context is complex and bypass-prone.
- Use maintained parser-based allowlist sanitizer.

### 9. Is database data trusted?

Expected answer points:

- No; stored attacker/third-party content remains untrusted.
- Encode at output context.

### 10. How test XSS?

Expected answer points:

- Trace sources to sinks across stored/reflected/DOM contexts.
- Sanitizer corpus, raw APIs, URLs, CSP, third-party/admin/log viewers.
