# Changelog

## 0.8.0

### Changed

- The client calls the API at `https://api.hostsherlock.com` by default. Versions up to 0.7.0 call `https://api.emailsherlock.com`, the API's previous host name. It keeps working until a date we announce separately. Code that sets `base_url` to the old host keeps calling it until you change that.
- The raw client is regenerated from the current OpenAPI spec. `GuardApi.record_guard_events()` now returns `RecordGuardEvents202Response` with the `accepted` and `rejected` counts of the batch; `es.guard.record_events()` still returns nothing and accepts a 202 with or without that body. The lookalike candidates response gains `registered_count`, `mail_capable_count` and `highest_risk_domain`. The verify `reason` list gains `mailbox_full`. The two DMARC setup calls decode a 400 (`client_id_required`, a provider key without `X-Client-Id`). Descriptions are reworded.

## 0.7.0

### Added

- `es.domains.parking(domain)`: whether a domain is parked, on which parking network, on what evidence, and whether its DNS records stop others sending mail in its name (`GET /v1/domains/{domain}/parking`). Works for any domain and is charged like one standard verify; a `pending` answer is not charged. A 402 raises `InsufficientCreditsError`, a 403 `ForbiddenError`, a 422 `ValidationError`, a 429 `RateLimitError`. An enum value newer than this SDK version reads as `"unknown_default_open_api"` on `status` and on a signal's `type`.
- Models `ParkedDomainResource`, `ParkedDomainResourceForgeable` and `ParkedDomainResourceSignalsInner` are exported.

### Changed

- The raw client is regenerated from the current OpenAPI spec. Besides the new endpoint, the description of `DmarcSetupResourceWatchSlots` now says it counts the domains under the limit that applies to your account.

## 0.6.0

### Added

- `es.lookalike.candidates(domain)`: the lookalike domains found for one of your brand's own domains, highest risk first, as the lookalike dashboard lists them. Free. Needs lookalike monitoring on your account. An enum value newer than this SDK version reads as `"unknown_default_open_api"` on `state`, `risk_band` and `status`.

### Changed

- The raw client is regenerated from the current OpenAPI spec. Besides the new endpoint, the description of `VerifyJobResponse.results` now names the per-item `error` values.

## 0.5.0

### Added

- `es.probe_credits_remaining` and `es.validations_remaining`: the two balances the API reports, read from `X-Probe-Credits-Remaining` and `X-Validations-Remaining` (falling back to the older header names). `validations_remaining` stays `None` on a paid plan, where standard verify is unlimited.

### Changed

- An argument the generated client refuses (`limit=0`, a `protected` entry without `name`) raises `EmailsherlockError` with `code="invalid_argument"`, no longer `code="network_error"`.
- A response the generated models refuse (for example a field of another type) raises `EmailsherlockError` with `code="invalid_response"`, no longer `code="network_error"`.
- An enum value newer than this SDK version no longer fails the response: that field reads as `"unknown_default_open_api"` (`11184809` on an integer enum such as `range_days`, the generator's own placeholder), on a single field and on each unknown entry of a list, and the rest of the response arrives. A model you build yourself still refuses a value the spec does not list.
- `InsufficientCreditsError.credits_remaining` reads `X-Probe-Credits-Remaining` first.

### Deprecated

- `es.credits_remaining`: holds the same value as `probe_credits_remaining`.

## 0.4.0

The raw client is regenerated from the current OpenAPI spec, and the sugar layer reaches the four new endpoint groups. Named errors, `credits_remaining` / `rate_limit`, the env-var key fallback and `X-Client-Id` work on every new method.

### Added

- `es.deliverability`: `list_addresses()`, `latest(id)` (the pre-send gate), `list_checks(id, limit=, offset=)`, `get_check(id)`, `set_webhook(id, url)` (returns the signing secret once) and `delete_webhook(id)`.
- `es.dmarc`: `start(domain)`, `check(domain)`, `summary(domain, range=)`, `reports(domain, from_=, to=, reporter=, limit=, offset=)` and `sources(domain, range=, result=, check=, limit=, offset=)`.
- `es.tls_rpt`: `reports(domain, range=, limit=, offset=)`.
- `es.domains`: `changes(domain, limit=, offset=)` and `next_steps(domain)`.
- `es.impersonation`: `analyze(from_, protected, display_name=, reply_to=, dmarc=)`. Costs credits; every other new method is free.
- `client_id` option and `with_client_id()` send the `X-Client-Id` header, so a provider account's key can work inside one of its tenants. The current id is readable as `client.client_id`. (Merged after 0.3.0 was published, so it ships here.)
- The response models of the new methods are exported from `emailsherlock`.

### Changed

- The doc comments in the generated client point at https://www.hostsherlock.com/api/docs.
- Verify results now require the `relay`, `parked` and `spam_trap` fields, as the spec marks them required.

## 0.3.0

The client is now generated from the EmailSherlock OpenAPI spec (raw client +
pydantic models in `emailsherlock._generated`), with a thin hand-maintained
sugar layer on top. The v0.2.0 public surface still works.

### Added

- `es.credits()` reads the account status (credit buckets, rate limit, plan, sandbox flag).
- `es.verify.submit_job(emails=...)` and `es.verify.get_job(job_id)` for asynchronous verification jobs.
- `es.guard.record_events(events)` records Email-Guard decision events.
- `decision` result field on single and batch results.
- `is_verify_result(item)` type guard for batch entries; all model types are exported.

### Changed

- **Now depends on `urllib3`, `pydantic`, `python-dateutil`, `typing-extensions`** (was zero-dependency). Minimum Python is 3.9 (was 3.8). This is the trade-off for generating the client from the spec instead of hand-maintaining it.
- Named error classes (`AuthenticationError`, `InsufficientCreditsError`, `RateLimitError`, …), `credits_remaining`, `rate_limit`, and the `ES_KEY` / `EMAILSHERLOCK_API_KEY` env fallback are unchanged.
- Result attributes keep the wire names (`catch_all`, `mx_record`, `free_email`, `checked_at`), same as 0.2.0. `VerifyResult` remains as an alias of the generated `VerifyResultResponse`; `batch().results` is still a flat list of results / per-item errors.
- `ValidationError` now also covers `404` (job not found).

## 0.2.0

Verify response v2 fields on the hand-written client. `VerifyResult` gains `deliverable`, `reason`, `mx_record`, `free_email`, `checked_at` and a `domain` object (`VerifyDomain`: types, trust score, SPF/DKIM/DMARC and other mail-security signals). The new fields are `None` on older API responses.

### Fixed

- A result with `score: null` (verdict `unknown`) no longer raises.

## 0.1.0

Initial release: `verify.single` / `verify.batch`, named error classes, credit and rate-limit accessors. Zero dependencies.
