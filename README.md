# emailsherlock-sdk

Official Python client for the [EmailSherlock](https://www.hostsherlock.com) email-verification API. Verify one address or a batch over HTTPS with an API key. Get an API key at https://www.hostsherlock.com/api. Want to try a single address by hand first? The free [email verification](https://www.hostsherlock.com/verify) tool runs the same checks in the browser.

Python 3.9+. Built on `urllib3` + `pydantic`; the client and models are generated from the OpenAPI spec, with a thin hand-maintained layer for the ergonomics below.

## Install

```bash
pip install emailsherlock-sdk
```

The distribution is `emailsherlock-sdk`; the import is `emailsherlock`:

```python
from emailsherlock import Emailsherlock
```

## Quick start

```python
import os
from emailsherlock import Emailsherlock

# reads the key from the environment, never hard-code it
es = Emailsherlock(api_key=os.environ["ES_KEY"])

result = es.verify.single(email="jane@acme.com")

print(result.result)  # "valid"
print(result.score)   # 0.95
```

Called with no argument, `Emailsherlock()` reads `ES_KEY` (or
`EMAILSHERLOCK_API_KEY`) from the environment.

## Batch

Up to 100 addresses per call:

```python
from emailsherlock import is_verify_result

batch = es.verify.batch(emails=["jane@acme.com", "sales@acme.com"])

for item in batch.results:
    if is_verify_result(item):
        print(item.email, item.result)
    else:  # BatchItemError
        print(item.email, "failed:", item.error)
```

## Async jobs

For large lists, submit a job and poll it. Every address runs the full pipeline
including the SMTP probe, so the results carry definitive inbox verdicts:

```python
import time

job = es.verify.submit_job(emails=["a@acme.com", "b@acme.com"])
while job.status != "completed":
    time.sleep(2)
    job = es.verify.get_job(job.id)

print(job.results)
```

## Account status

```python
account = es.credits()
account.credits.total  # spendable credits
account.sandbox        # True on an es_test_ key
```

## Email-Guard events

Record Email-Guard decision events (free, no credits). The full address is never
sent, only the domain:

```python
es.guard.record_events([
    {"domain": "mailinator.com", "verdict": "disposable", "action": "deny",
     "reasons": ["disposable_provider"], "degraded": False, "source": "local"},
])
```

## Deliverability checks

Send a test message to one of your check addresses, then read the verdict before a campaign goes out. Free:

```python
addresses = es.deliverability.list_addresses().addresses
gate = es.deliverability.latest(addresses[0].id)  # the pre-send gate, no live probe
if gate.has_result:
    print(gate.verdict.score, gate.verdict.verdict_band)

hook = es.deliverability.set_webhook(addresses[0].id, "https://hooks.example.com/es")
hook.webhook.secret  # shown on this call only, store it
```

`list_checks(id, limit=, offset=)`, `get_check(id)` and `delete_webhook(id)` cover the rest.

## DMARC

`start()` watches a domain and returns the DMARC record to publish; `check()` looks it up again. The report reads need your account's report address in the domain's DMARC record; watching a domain alone does not unlock them. Free:

```python
setup = es.dmarc.start("acme.com")
print(setup.status, setup.record)

summary = es.dmarc.summary("acme.com", range=7)  # 7 or 30 days
print(summary.aligned_pct)
```

`reports(domain, from_=, to=, reporter=, limit=, offset=)` lists the aggregate reports (`from_` is sent as `from`, a `date` or `"YYYY-MM-DD"`), and `sources(domain, range=, result=, check=, limit=, offset=)` the rows of the senders table.

## TLS-RPT

Needs your account's report address in the domain's TLS-RPT record. Free:

```python
page = es.tls_rpt.reports("acme.com", range=30, limit=50)
for report in page.reports:
    print(report.reporter, report.failure_count)
```

## Domain changes and next steps

`changes()` reads the timeline of a domain you watch. `next_steps()` needs your account's report address in the domain's DMARC record. Free:

```python
for change in es.domains.changes("acme.com", limit=20).changes:
    print(change.created_at, change.title)

steps = es.domains.next_steps("acme.com")
print(steps.policy.value, len(steps.unaligned_sources))
```

## Parked domains

`parking()` tells whether any domain is parked, on which parking network, on what evidence, and whether its DNS records stop others sending mail in its name. It works for any domain, not only the ones you watch, and is charged like one standard verify: free within your monthly verify allowance (unlimited on a paid plan), then credits. While we have not crawled the domain yet, `status` is `"pending"`, every other field is `None` or empty, and the call is not charged; for a domain new to us the crawl is queued, so ask again in a few minutes.

```python
res = es.domains.parking("example-parked.com")
print(res.status, res.parked, res.network)
for s in res.signals:
    print(s.type, s.value)          # e.g. asn AS395082
if res.forgeable:
    print(res.forgeable.null_mx, res.forgeable.dmarc_enforced)
```

With no allowance and no credits left it raises `InsufficientCreditsError` (402), with a sandbox key `ForbiddenError`, for a path that holds no domain name `ValidationError` (422), and once your account queued its daily number of crawls for new domains `RateLimitError` (429).

## Lookalike domains

`candidates()` lists the lookalike domains found for one of your brand's own domains, highest risk first. It needs lookalike monitoring on your account. While `status` is `"scanning"`, an empty list means the first check has not finished. Free:

```python
found = es.lookalike.candidates("acme.com")
for c in found.candidates:
    print(c.domain, c.risk_band, c.state)
```

## Impersonation

Score whether a sender poses as one of the people or organisations you protect. Send the header fields only, no subject or body. This call costs credits:

```python
verdict = es.impersonation.analyze(
    "thomas.berger.ceo@gmail.com",
    [{"name": "Thomas Berger", "domains": ["acme.de"]}],
    display_name="Thomas Berger",
)
print(verdict.risk, verdict.score)  # "high", 60
```

`reply_to=` and `dmarc=` are optional. List the domains and addresses each identity really sends from; without them, genuine mail from that identity scores like a forgery.

## Working for a tenant (`X-Client-Id`)

If your key belongs to a provider account, you can run calls inside one of its tenants. Usage, verify jobs (and their refunds), deliverability addresses and Guard events then land on that tenant. Pass the tenant's numeric id as `client_id`, or derive a second client from an existing one:

```python
es = Emailsherlock(api_key=os.environ["ES_KEY"], client_id=1234)
es.verify.single(email="jane@acme.com")

# or: same key, base URL and timeout, a different tenant
other = es.with_client_id(5678)
other.client_id  # 5678
```

`with_client_id()` returns a new client and leaves the original unchanged, so each keeps its own credit and rate-limit readings. Without `client_id` the key works in its own account and no header is sent.

Poll a job with the same client that submitted it. A job submitted for a tenant is only visible with the same `X-Client-Id`.

Failures you can hit:

- 404 `client_not_found` (`ValidationError`): the id is not one your key may reach.
- 403 `forbidden` (`ForbiddenError`): the tenant is blocked from the API.
- 400 `client_id_not_allowed` (`ValidationError`): the key is not a provider key.

Read the server code from `err.code`. A `client_id` that is not a positive integer raises `EmailsherlockError` with code `config_error` before any request is sent.

## The result object

`VerifyResult` mirrors the API JSON:

| attribute    | type  | meaning                                                         |
|--------------|-------|-----------------------------------------------------------------|
| `email`      | str   | the address you sent                                            |
| `result`     | str   | `valid` · `invalid` · `catch_all` · `disposable` · `role` · `unknown` |
| `mx`         | bool  | the domain has reachable MX records                             |
| `disposable` | bool  | throwaway / temporary-mail provider                             |
| `role`       | bool  | role address such as `info@` or `sales@`                        |
| `catch_all`  | bool  | host accepts mail for any local part                            |
| `score`      | float or None | 0–1 confidence, higher is safer to send to. `None` when no confidence could be computed (e.g. `unknown` results) |
| `freshness`  | str   | `fresh` · `cached_recent` · `cached_stale_refreshed`            |
| `deliverable`| bool? | proven via SMTP: True accepted, False provably bad, None unproven |
| `reason`     | str?  | why the pipeline decided (`mailbox_accepts`, `greylisted`, …)   |
| `mx_record`  | str?  | the primary MX host, when one was resolved                      |
| `free_email` | bool? | the domain is a freemail provider                               |
| `checked_at` | str?  | when the verification ran (ISO 8601)                            |
| `domain`     | obj?  | domain-level intelligence (SPF, DKIM, DMARC, score, blacklists, …) |
| `decision`   | obj   | `recommendation` (allow · deny · review) + `reasons`            |

Every field and model is generated from the [OpenAPI spec](https://www.hostsherlock.com/api/docs); editors autocomplete the full shape.

## Credits and rate limits

Two balances apply. Standard verify draws on your monthly validations, deep verify
of catch-all and unknown addresses draws probe credits. After every call that
reports them:

```python
es.probe_credits_remaining   # e.g. 41
es.validations_remaining     # e.g. 950, or None on a paid plan (unlimited)
es.rate_limit                # {"limit": 60, "remaining": 59, "reset": 1700000000}
```

`es.credits_remaining` still holds the probe-credit balance and is deprecated.

## Errors

Every failure raises a subclass of `EmailsherlockError`:

| class                       | HTTP | when                                          |
|-----------------------------|------|-----------------------------------------------|
| `AuthenticationError`       | 401  | missing or invalid API key                    |
| `ForbiddenError`            | 403  | key lacks the endpoint's scope (`required_scope`) |
| `InsufficientCreditsError`  | 402  | not enough credits (`credits_required`, `credits_remaining`) |
| `RateLimitError`            | 429  | rate limit hit (`retry_after`, `limit`, `remaining`, `reset`) |
| `ValidationError`           | 400 / 404 / 422 | the request was rejected, or the job, address or domain was not found |
| `ServiceUnavailableError`   | 503  | the service could not answer (on a verify call the credit is auto-refunded) |

Any other status, such as 409 from `dmarc.start()`, raises `EmailsherlockError` itself; read `err.status` and `err.code`.

A call can also fail without an HTTP error status. It then raises `EmailsherlockError` with `err.status` unset and one of these codes:

| `err.code`         | when                                                                 |
|--------------------|----------------------------------------------------------------------|
| `invalid_argument` | an argument was refused before any request went out (`limit=0`, a `protected` entry without `name`) |
| `invalid_response` | the API answered, but the response does not fit this SDK version's models (for example a field of another type); updating the SDK reads it |
| `network_error`    | the request did not complete (connection, timeout)                   |

A value newer than your SDK version in a field with a fixed set of values (a `result` added to verify, a domain type) does not fail the call. That field reads as `"unknown_default_open_api"` (`11184809` on a numeric field such as `range_days`), and the rest of the response arrives as usual. Updating the SDK reads the new value itself.

```python
from emailsherlock import RateLimitError

try:
    es.verify.single(email="jane@acme.com")
except RateLimitError as err:
    print(f"retry after {err.retry_after}s")
```

## API host

The client calls `https://api.hostsherlock.com` since version 0.8.0. Earlier versions call `https://api.emailsherlock.com`, the API's previous host name. It keeps working until a date we announce separately, so update the SDK before then.

## License

MIT. Full API reference: https://www.hostsherlock.com/api/docs
