# Android NationStates MVP Plan

## Outcome

Ship an installable Android application that lets one player securely sign in to
one NationStates nation, view a useful nation dashboard, review current issues,
and deliberately answer or dismiss an issue through the official NationStates
API.

The MVP is complete only when the release candidate can be built reproducibly,
installed on an Android emulator and a physical device, and exercised through
the full sign-in-to-issue-result flow without exposing credentials.

## Product Boundaries

### Included in the MVP

* Single-nation sign-in with nation name and password.
* Secure persistence of a reusable NationStates authentication value using an
  Android Keystore-backed implementation; the password is discarded after the
  initial successful exchange whenever the API-provided authentication values
  allow it.
* A dashboard showing nation name, flag, region, category, population, motto,
  unread count, and current issue count.
* Pull-to-refresh/manual refresh with a visible last-updated time and clear
  loading, offline, rate-limited, authentication-expired, and server-error
  states.
* Issue list and issue detail screens showing the issue text and all options.
* A confirmation step before answering or dismissing an issue.
* Result display after an issue action, including legislation description and
  any rankings, unlocks, reclassifications, or policy changes returned by the
  API.
* Sign out/account removal that deletes local authentication material and
  nation-specific cached data.
* Local caching sufficient to show the most recently loaded dashboard and issue
  data while offline, clearly labeled as cached.
* Accessibility basics: screen-reader labels, scalable text, sufficient color
  contrast, and touch targets suitable for Android.

### Deferred until after MVP

* Multiple nations or account switching.
* Background polling, scheduled sync, and notifications.
* Telegrams, World Assembly voting, cards, regional message boards, dispatch
  editing, recruitment, and other gameplay commands.
* AI-generated issue advice or automated gameplay actions.
* Tablet-specific layouts, widgets, and Play Store production rollout.

Deferring background work keeps the first release honest: refresh happens only
while the app is active and user-visible. Android WorkManager integration can be
designed after the foreground flow is reliable.

## Technical Direction

### Baseline stack

Use Python 3.12, Poetry, Toga for the UI, and Briefcase for Android packaging.
This follows the repository's Python-first constraint while producing a Gradle
Android project and APK. Keep the choice behind a time-boxed platform spike:
native Android access is a release gate, not an assumption.

The spike must prove all of the following before feature development begins:

1. A minimal Toga application builds and launches on the target Android API
   range from Windows.
2. Python can call the Android Keystore-backed credential adapter without
   placing secrets in Python preferences, logs, or generated build files.
3. An HTTPS request can be made with the required identifying User-Agent and
   response headers can be read for authentication and rate-limit handling.
4. The app can persist and reload non-secret SQLite data across restarts.
5. A signed release APK or AAB can be produced using credentials supplied only
   at build time.

If any spike item cannot be demonstrated cleanly, preserve the Python core and
replace only the Android presentation/bridge layer with a small Kotlin host
using Chaquopy. Record that deviation in an architecture decision record before
continuing.

### Package boundaries

```text
src/nationstates_app/
    api/          # HTTP transport, rate limiting, auth headers, XML parsing
    core/         # use cases and domain-level errors
    models/       # immutable domain models
    storage/      # cache repositories and migrations
    services/     # session, dashboard, issue orchestration
    android/      # Toga views and Android platform adapters
tests/
    unit/
    integration/
    policy/
docs/
```

Rules:

* UI views call use cases; they never make HTTP requests or parse XML.
* The API client is the only component allowed to contact NationStates.
* Core, API parsing, and service behavior run under normal desktop Python tests
  without an emulator.
* Platform services are protocols with fake implementations for tests.
* Logs use structured event names and never include passwords, PINs, autologin
  values, prepared tokens, or private response bodies.

### API and session behavior

* Send a descriptive, configurable User-Agent on every request.
* Use HTTPS only and combine compatible shards into one request.
* Centralize rate limiting and honor the server's rate-limit and retry headers;
  do not run unbounded retries.
* Start authentication with `X-Password`, capture `X-Autologin` and `X-Pin`
  when supplied, and prefer the current PIN for subsequent requests.
* Treat HTTP 409/session conflicts as an explicit reauthentication state rather
  than silently looping with the password.
* Model issue actions as prepare/confirm/execute where supported. For the
  NationStates issue command's current single-call behavior, still require a
  local user confirmation immediately before the state-changing request and
  reject stale issue/option selections.
* Parse XML defensively: required fields produce typed errors; optional and
  unknown fields do not crash the app.

### Persistence and security

* Store secrets only through an Android Keystore-backed adapter. SQLite stores
  normalized nation/dashboard/issue cache data and migration metadata, never
  authentication headers or passwords.
* Disable cleartext network traffic in Android configuration.
* Exclude secret stores and user data from Android backup unless a reviewed,
  encrypted restoration design is added.
* Redact secrets in exception messages, crash reports, CI logs, fixtures, and
  screenshots.
* Account removal is transactional from the user's perspective: credentials
  become unavailable first, then caches are deleted; partial cleanup is retried
  safely on next launch.

## Delivery Milestones

### M0 — Repository and decision baseline

Deliverables:

* Poetry `pyproject.toml`, lock file, `src/` layout, test configuration, and
  supported Python declaration.
* `README.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, architecture overview, and an
  ADR recording the selected Android stack.
* Synchronized version sources beginning at `0.1.0-dev.1`.
* CI for tests, docs, policy checks, and Android debug packaging.
* Release-hygiene tests adapted from PolyFi-Ranked.

Exit gate: a clean checkout installs with Poetry, all policy tests pass, and CI
retains a debug Android artifact.

### M1 — Android platform spike

Deliverables:

* Launchable one-screen Android app.
* Keystore, HTTPS/User-Agent, SQLite, and signing proofs described above.
* Emulator setup and build/run documentation.

Exit gate: all five spike proofs are captured in automated tests where possible
and a short manual verification record where Android instrumentation is
required. Resolve the Toga-versus-Kotlin-host decision here.

### M2 — Tested NationStates core

Deliverables:

* Central request/response transport with injectable clock and HTTP adapter.
* Rate-limit state and bounded retry policy.
* Authentication session lifecycle and redaction utilities.
* XML parsers and typed models for dashboard shards, issues, and issue results.
* SQLite repositories and migrations for non-secret cached data.

Exit gate: unit and integration tests cover successful flows, malformed XML,
timeouts, offline behavior, rate limiting, 409 conflicts, expired sessions,
redaction, migration, and cache replacement.

### M3 — Sign-in and dashboard vertical slice

Deliverables:

* First-run sign-in UI with validation and progress/error states.
* Secure session persistence and complete sign-out/account removal.
* Dashboard and manual refresh using combined shards.
* Cached/offline presentation with last-updated metadata.

Exit gate: a user can sign in, force-stop/reopen, see the dashboard, refresh,
go offline, see labeled cached data, and remove the account with no secret left
in ordinary app storage.

### M4 — Issues vertical slice

Deliverables:

* Issue list, issue detail, option selection, dismiss choice, and confirmation.
* Stale-selection protection and single-submit guard.
* Issue-result screen and dashboard refresh after a successful action.
* Focused tests proving no action occurs before confirmation and no automatic
  choice is made.

Exit gate: on a test nation, the user can answer and dismiss issues, see the
server result, and recover clearly from network, authentication, expiry, and
already-resolved errors without accidental duplicate submission.

### M5 — Release candidate

Deliverables:

* Signed APK and AAB build paths with secrets supplied by CI environment only.
* GitHub Actions equivalents for pull-request validation, default-branch
  artifacts, version-triggered prerelease/stable GitHub Releases, and retained
  APK/AAB artifacts. Do not publish a Python package unless a separately useful
  Python distribution is intentionally introduced.
* User and contributor documentation, privacy/security notes, and changelog.
* Regression test matrix and manual device checklist.

Exit gate: the same version is present in every authoritative location; tests,
docs, release hygiene, and Android builds pass from a clean checkout; the signed
candidate installs and completes the MVP flow on an emulator and at least one
physical supported device.

## Verification Matrix

| Area | Automated evidence | Manual/device evidence |
| --- | --- | --- |
| API | Fake-server integration tests for headers, XML, auth, rate limits, retries, and errors | Test-nation smoke against the live API |
| Security | Redaction tests, storage contract tests, secret scans | Inspect app data, logs, backup behavior, and sign-out cleanup |
| Persistence | Repository and migration tests | Force-stop, relaunch, upgrade, offline launch |
| UI | Presenter/view-model tests and supported Toga UI tests | TalkBack, font scaling, rotation, offline and error-state review |
| Android | Briefcase/Gradle debug build in CI | Emulator plus physical-device install and smoke |
| Release | Version, changelog, workflow, artifact-name, and signing-config policy tests | Install the exact retained release artifact |

No milestone is accepted solely because an APK was produced. Its relevant user
flow and failure paths must also be demonstrated.

## Initial Backlog Order

1. Add repository baseline files and release-policy tests.
2. Implement the five-proof Android platform spike.
3. Record the final UI/bridge ADR.
4. Implement domain models and XML fixtures/parsers.
5. Implement transport, User-Agent, rate limiter, and typed errors.
6. Implement secure session and cache repositories.
7. Build sign-in and dashboard end to end.
8. Build issue review and confirmed action end to end.
9. Harden accessibility, offline/error behavior, and account deletion.
10. Add signed release automation and run the release-candidate matrix.

## MVP Success Measures

* A new user can install, sign in, and reach current nation data without setup
  outside the app.
* Every state-changing gameplay request requires an immediate, explicit user
  confirmation.
* The app remains understandable during offline, rate-limit, authentication,
  and malformed-response failures.
* No plaintext credential or reusable authentication secret appears in source,
  ordinary preferences, SQLite, logs, fixtures, build artifacts, or CI output.
* A clean checkout can reproduce the tested Android artifacts using documented
  commands.

## Authoritative References

* NationStates API: <https://www.nationstates.net/pages/api.html>
* BeeWare Android tutorial: <https://tutorial.beeware.org/tutorial/tutorial-5/android/>
* Briefcase documentation: <https://briefcase.beeware.org/en/stable/>
* Toga Android support: <https://toga.beeware.org/en/stable/reference/platforms/android/>
* Android Keystore: <https://developer.android.com/privacy-and-security/keystore>
* Android persistent work guidance (post-MVP):
  <https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work>

Recheck these references when implementing their respective milestones; tool,
platform, and API behavior may change after this plan is written.
