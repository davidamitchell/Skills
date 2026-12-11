---
name: remote-client-etiquette
version: "1.2"
description: Governs how software behaves as a client of a service it does not own — HTTP APIs, scraped sites, webhooks, third-party SDKs — by obeying server signals (status codes, Retry-After, rate-limit headers, robots.txt) before falling back to bounded backoff. Use when assessing an external service before building against it, or when writing, designing, or reviewing any code that calls an external service or crawls a site.
---

# Skill: Remote Client Etiquette

## When Not to Use

- When designing the API or service being called (the server side) — use swe, which covers REST constraints and integration patterns
- When the task is messaging between systems you operate and own end to end — use the Enterprise Integration Patterns in swe
- When the task is to write tests for client code without deciding client behaviour — use tdd, then return here for the behaviours to specify
- When the task is to review code changes in general — use code-review, which applies this skill's checklist to outbound calls
- When a single local call to an internal dependency needs a timeout and nothing more — apply a timeout directly; this skill governs shared, rate-limited, or third-party services

---

## Interaction Protocol

Before starting, establish:

1. Who owns the remote service, and does it publish terms, quotas or an official API? Prefer the official API to scraping. Pacing follows the server's run-time signals; record documented limits and quotas as planning inputs (does the job fit, how long will it take) and as a floor where the server sends no signal.
2. Is the operation safe to repeat (idempotent), or does it carry an idempotency key?
3. Is the caller interactive (a user is waiting) or batch (a job can wait minutes)?
4. Which existing component already performs outbound calls? Extend it; do not add a second one.

Output style: state decisions as rules with the reason; name each header or status code exactly; record any decision that changes load on a third party with `adr`.

---

## Inputs and Outputs

**Input**: Code, design, or requirement involving calls to a service the author does not own  
**Output**: A client design or review findings that obey the authority order in this skill; a list of the signals the remote service actually sends; the offline test cases that prove each rule  
**Composability**: Use after swe (which chooses the integration style) and before tdd (which turns the rules below into failing tests); use adr to record the chosen limits and fallbacks once; use code-review to audit outbound calls against the checklist in section 5; use citation-discipline when citing RFCs in a decision record

---

## Purpose

A remote service states how much load it accepts through status codes, response headers, robots.txt, and published documentation. A client that uses a fixed delay or blind retries ignores that statement, and the result is bans, retry storms, or wasted time. Apply the same rules in every project, defined once, and consume them through a single outbound-call component.

**Foundations**:

- IETF – RFC 9110 (HTTP Semantics): Retry-After, idempotent methods, conditional requests, User-Agent
- IETF – RFC 6585 (429 Too Many Requests)
- IETF – RFC 9309 (Robots Exclusion Protocol)
- IETF – RFC 9111 (HTTP Caching)
- IETF – Internet-Draft draft-ietf-httpapi-ratelimit-headers (RateLimit, RateLimit-Policy)
- IETF – RFC 9413 (Maintaining Robust Protocols): critique of the robustness principle
- Jon Postel – the robustness principle (RFC 793)
- Amazon Builders' Library – Timeouts, retries, and backoff with jitter
- Google SRE Book – Handling Overload; Addressing Cascading Failures (retry budgets)
- Michael Nygard – Release It! (circuit breaker)

---

## 1. Principle: Authority Order

Decide how long to wait, and whether to call at all, in this order. A lower level applies only when higher levels give no usable answer.

1. **The server's instruction.** robots.txt rules, `Retry-After`, rate-limit headers, documented quotas.
2. **The client's own floor.** A default minimum interval per host. A server hint can raise it and never lowers it.
3. **Bounded backoff.** Exponential delay with jitter and a cap, only for a retryable failure that carries no usable signal.

Separate mechanism from policy (Single Responsibility, Open/Closed): one fetch component owns pacing, retry, and caching; callers supply a request and receive a result. Callers never use the HTTP library directly (Dependency Inversion), so a new rule is added in one place.

---

## 2. Robustness Principle, Applied

Postel's rule (be conservative in what you send, liberal in what you accept) holds for a client only in a bounded form. RFC 9413 shows that unbounded tolerance entrenches faults.

- **Send strictly.** Emit valid requests, a valid method, and a descriptive `User-Agent` naming the software and a contact URL or address.
- **Parse tolerantly.** Accept `Retry-After` as delta-seconds or HTTP-date, trim whitespace, accept both legacy (`X-RateLimit-*`, `RateLimit-Limit/Remaining/Reset`) and current-draft (`RateLimit`, `RateLimit-Policy`) names, and match header names case-insensitively.
- **Fail safe, never fail open.** A malformed signal never means "no limit". Fall back to the level-3 backoff, log the anomaly, and keep the floor.
- **Do not silently repair.** Record the malformed value so the discrepancy is visible; do not guess a shorter wait than the server could have meant.

---

## 3. Rules

### 3.1 Before the first request

- Identify the client: set `User-Agent` with product name, version, and contact.
- Prefer the published API and its limits over scraping HTML.
- When crawling or scraping pages (not when calling a documented API), fetch robots.txt per host and obey it. A 4xx response means no restrictions; a 5xx response or unreachable file means treat the host as disallowed (RFC 9309). Cache it for no more than 24 hours unless the file is unreachable (RFC 9309 §2.4). Honour `Crawl-delay` when present; it is non-standard but can only slow the client.
- Re-check robots.txt after each redirect to a new host.

### 3.2 Reduce the number of calls

- Cache successful responses only; store body, status, and headers. Never cache errors.
- Use conditional requests (`If-None-Match` with `ETag`, `If-Modified-Since`) and honour `Cache-Control`.
- Limit concurrency per host. For a scraped site that states no limit, send one request at a time, the lowest load possible, and raise concurrency only while latency and error rate stay level.
- Ignore rate-limit headers on responses served from cache; they describe an earlier moment.

### 3.3 Read every response

Read status and headers before the body. Then:

| Condition | Action |
|---|---|
| 429 or 503 with `Retry-After` | Wait at least that long; add jitter on top, never subtract |
| Rate-limit headers report remaining quota of 0 | Wait until the stated reset (read the value as seconds from now unless the header's specification or the service's documentation says it is an epoch time; a value larger than the current epoch time in seconds can only be an epoch time) |
| Rate-limit headers report remaining quota that, at the current rate, runs out before the reset | Lower the rate so the remaining quota lasts until the reset |
| 429, 500, 502, 503, 504, or transport error with no usable header | Retry with capped exponential backoff and full jitter |
| Any other 4xx | Do not retry; fail with the status |
| 3xx | Follow up to a configured hop limit; stop on loops (RFC 9110 §15.4) |

### 3.4 Bound every retry

- Retry only idempotent operations, or operations protected by an idempotency key. Never retry a non-idempotent call that may have succeeded.
- Set three limits together: attempts per request, a total deadline, and a shared retry budget across the client. Without a better basis, use Google's defaults: up to three attempts per request and retries at most 10% of requests (Google SRE Book, ch. 21, Handling Overload); fewer when the backoff delays would not fit inside the deadline.
- Retry at one layer only. Where an SDK or proxy already retries, disable the other layer to avoid multiplication.
- Cap any server-requested wait. Set the cap to the time left in the caller's deadline. When the wait exceeds it, stop and report the reason instead of holding the job open.
- After repeated consecutive failures from one host, open a circuit: stop calling, report, and probe again after a cool-off. Set the failure count and cool-off in configuration and record their basis with `adr`, as for the hop limit and concurrency.

### 3.5 Record what the server sends

- For each remote service, record which limit signals it actually sends and any it sends that the client does not read. Keep this record next to the integration documentation.
- Log every throttling event (status, wait, source of the wait) so limits are observable.

---

## 4. Testing

Specify these cases as offline tests with a mock transport and an injectable clock and sleep function; no test touches the network or waits in real time.

- `Retry-After` as seconds, as HTTP-date, and malformed
- Quota-spent headers, both legacy and current names, reset as seconds and as epoch
- A 429 with no header backs off, with the delay capped
- Other 4xx is not retried; retry limit, deadline, and budget are enforced
- A wait above the cap stops the run
- robots.txt: allowed, disallowed, 4xx, 5xx, and re-check after redirect
- Only successful responses are cached
- Non-idempotent methods are not retried

### Assessing a Service

When assessing a service before building against it, report two things separately:

1. **Signals**: the status codes it uses for limiting (429, 503, or others such as 403), `Retry-After`, and any rate-limit headers (`RateLimit-*`, `X-RateLimit-*`, or its own names), observed from real responses where possible. These set the pacing.
2. **Documented terms**: quotas, caps, concurrency limits and secondary limits the service publishes. These decide whether the planned job fits and how long it takes, and set the floor where no signal is sent.

A missing documented rate is not a gap when the service sends signals. When it sends neither signals nor documented limits, say so, start at the local floor, and treat any ban or challenge as a stop.

---

## 5. Review Checklist for Outbound Calls

- [ ] All calls pass through one component; no direct HTTP library use elsewhere
- [ ] `User-Agent` identifies the client and a contact
- [ ] robots.txt or the service's published policy is obeyed
- [ ] Status and headers are read before the body
- [ ] Server signals override local defaults; the local floor is never lowered
- [ ] Malformed signals fall back to a conservative wait, not to no wait
- [ ] Retries are limited by attempts, deadline, and budget, at one layer, for idempotent calls only
- [ ] Waits are capped and fail loudly
- [ ] Tests run offline with an injected clock
- [ ] Every hard-coded rate figure is the local floor, a documented limit used where the server sends no signal, or a quota used for planning; none replaces a server signal

---

## 6. Where Sources Disagree

- **Jitter versus the header.** Cloud guidance randomises delays; RFC 9110 and API providers say to wait at least the stated time. Use the greater of the two, with jitter added on top of the server value.
- **Retry budgets.** Operator guidance recommends a shared budget; common libraries provide only per-request counts. Build the budget when the client makes many calls.
- **`Crawl-delay`.** Not in RFC 9309 and ignored by some crawlers. Honour it because it can only reduce load.
- **Rate-limit header names.** The IETF specification is still a draft and live services use older names. Read both.

---

## Failure Modes

- Using a fixed delay and ignoring `Retry-After` or rate-limit headers
- Reporting a missing documented rate as a gap when the server sends signals, or ignoring a documented quota that decides whether the job fits
- Treating a malformed `Retry-After` as zero, so the client retries immediately
- Retrying every 4xx, or retrying a POST that may already have taken effect
- Retrying at the SDK, the client, and the job layer at once, multiplying load
- Sleeping for an unbounded server-requested wait inside a time-limited job
- Caching error responses, so an outage is replayed after recovery
- Treating an unreachable robots.txt as permission
- Calling the HTTP library directly from feature code, so pacing rules are bypassed
- Testing with real sleeps or live requests, so the suite is slow or flaky
- Restating these rules in each repository's instructions instead of referencing this skill
