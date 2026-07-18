# AGENTS.md

## Project Overview

This repository contains the Android NationStates application.

The application should be implemented primarily in Python unless the existing project architecture establishes another requirement.

Before making architectural, automation, packaging, testing, versioning, release, or repository-policy decisions, inspect the following reference repository:

`https://github.com/Inspyre-Softworks/PolyFi-Ranked`

PolyFi-Ranked is the authoritative reference for Inspyre Softworks repository conventions.

## Required Reference Inspection

At the beginning of any task that affects project structure, automation, CI, releases, packaging, dependencies, testing, documentation, versioning, or contributor workflow:

1. Inspect the current default branch of `Inspyre-Softworks/PolyFi-Ranked`.
2. Read its root `AGENTS.md`.
3. Inspect its `.github/` directory.
4. Inspect its workflow files under `.github/workflows/`.
5. Read its `pyproject.toml`.
6. Read its `CONTRIBUTING.md`.
7. Inspect any repository-instruction files, including:

   * `.github/copilot-instructions.md`
   * `.github/git-commit-instructions.md`
   * `.zencoder/rules/repo.md`
8. Inspect relevant tests that enforce repository instructions or release hygiene.
9. Apply the same conventions to this repository where they are technically appropriate.

Do not rely on remembered or copied versions of PolyFi-Ranked’s conventions. Inspect the repository’s current contents before implementing related changes.

## Adaptation Rule

PolyFi-Ranked is a Windows-first desktop application. This project is an Android application.

Follow PolyFi-Ranked’s process and quality standards, but adapt platform-specific implementation details to Android.

Preserve applicable conventions such as:

* Poetry-based Python dependency management
* repository instruction structure
* test execution expectations
* changelog maintenance
* synchronized version metadata
* release hygiene
* automated release behavior
* documentation validation
* focused regression testing
* explicit packaging dependencies
* reproducible builds

Do not blindly copy:

* Windows-only scripts
* Inno Setup configuration
* Windows Task Scheduler integration
* PyInstaller settings
* Tkinter-specific guidance
* Windows registry behavior
* Windows launcher behavior
* platform-specific file paths

Replace those components with suitable Android equivalents while preserving the purpose of the original workflow.

## Source-of-Truth Priority

Use the following priority when instructions conflict:

1. The user’s current request
2. This repository’s nearest applicable `AGENTS.md`
3. This repository’s checked-in documentation and configuration
4. The current default branch of PolyFi-Ranked
5. Existing implementation patterns
6. General conventions

A more deeply nested `AGENTS.md` overrides this root file for files within its directory tree.

## Automation and Release Workflow

The automation and release process should follow the current model used by PolyFi-Ranked unless Android packaging requires a documented deviation.

Before changing automation:

* inspect PolyFi-Ranked’s current GitHub Actions workflows
* identify which jobs run on pull requests
* identify which jobs run on pushes to the default branch
* identify how version changes are detected
* identify how prereleases and stable releases are distinguished
* identify how artifacts are retained
* identify how tags and GitHub Releases are created
* identify which credentials and repository secrets are expected

Then implement the equivalent behavior for this project.

Android equivalents may include:

* building an APK
* building an Android App Bundle
* retaining APK and AAB workflow artifacts
* signing release builds
* publishing GitHub Releases
* optionally preparing Play Store artifacts
* publishing Python packages only when this repository contains a separately distributable Python package

Do not add PyPI publishing merely because PolyFi-Ranked publishes to PyPI. Only preserve publishing steps that apply to this project.

## Versioning

Keep all project version declarations synchronized.

Before modifying version behavior:

1. Inspect how PolyFi-Ranked declares and tests its version.
2. Identify every authoritative version location in this repository.
3. Update all required locations together.
4. Add or update tests that detect version drift.

Changes to shipped behavior, packaging, dependencies, Android integration, or release automation should normally include:

* an entry in `CHANGELOG.md`
* a version bump in every authoritative version location

Do not perform a second version bump when the current branch already contains an appropriate bump relative to its base branch.

## Dependency Management

Use Poetry for Python dependencies unless this repository explicitly documents another tool.

For a fresh checkout, the expected contributor setup should remain conceptually equivalent to:

```bash
poetry install --with dev --no-interaction
```

Use Android tooling only for Android-specific build requirements.

Keep Python dependencies in `pyproject.toml`. Keep Android SDK, Gradle, Buildozer, Briefcase, Chaquopy, or python-for-android configuration in their appropriate platform files.

Do not introduce an additional Python dependency manager without a documented reason.

## Testing

Before completing a change:

1. Run the tests relevant to the modified code.
2. Run the full Python test suite when practical:

```bash
poetry run pytest
```

3. Run repository-policy and release-hygiene tests.
4. Run Android packaging checks when platform files are affected.
5. Run documentation builds when documentation configuration or public behavior changes.

Add regression coverage for bug fixes and behavior changes.

Tests should cover applicable areas such as:

* NationStates API parsing
* authentication flows
* issue prepare-and-execute behavior
* rate-limit handling
* local persistence
* account removal
* background synchronization
* notification scheduling
* Android lifecycle handling
* configuration migration
* packaging metadata
* synchronized version declarations
* release workflow behavior

Do not claim a check passed unless it was actually run successfully.

## Repository Exploration

Before editing code:

1. Read this file completely.
2. Search for nested `AGENTS.md` files.
3. Inspect the files directly related to the requested change.
4. Locate existing tests for the affected behavior.
5. Check configuration and version declarations.
6. Review recent implementation patterns rather than creating a parallel architecture.

Prefer extending existing abstractions over creating duplicate systems.

## Implementation Guidance

Keep the application core separate from the Android user interface.

A preferred structure is:

```text
src/
    nationstates_app/
        core/
        api/
        models/
        storage/
        services/
        android/
tests/
```

Exact paths may differ based on the selected Android framework.

The reusable Python core should not depend directly on UI widgets.

Separate:

* API transport
* XML parsing
* authentication
* domain models
* persistence
* scheduling
* notification decisions
* presentation state
* Android UI code

Use explicit typing and small, testable functions.

Avoid:

* hidden global state
* plaintext credential storage
* duplicated API logic
* UI code performing direct HTTP requests
* unbounded background polling
* ignored API errors
* silent authentication failures
* hard-coded secrets
* logging credentials or authentication headers

## NationStates API Requirements

All NationStates API access must:

* use an identifying User-Agent
* pass through a centralized client
* obey rate limits
* honor retry headers
* avoid unnecessary requests
* combine compatible API shards when practical
* cache data where appropriate
* redact credentials from logs
* treat issue actions as state-changing operations
* verify prepared issue responses before execution

Do not implement automated gameplay actions beyond the user-approved scope.

## Security

Credentials must not be stored in source code, ordinary plaintext preferences, build logs, workflow logs, crash reports, or test fixtures.

Use the Android Keystore or the secure storage mechanism supported by the selected framework.

Tests must use fake credentials.

Production HTTP logging must redact or omit:

* passwords
* authentication headers
* session tokens
* prepared command tokens
* private API responses containing sensitive account data

## Documentation

Documentation should explain:

* contributor setup
* supported Python version
* Android SDK requirements
* local testing
* device or emulator execution
* debug builds
* release builds
* signing configuration
* required environment variables
* secrets used by CI
* application architecture
* NationStates API responsibilities

When modifying public behavior, update the relevant documentation and changelog in the same change.

## Commit and Pull Request Discipline

Inspect PolyFi-Ranked’s current commit and pull-request instructions before preparing commits or PR descriptions.

Keep commits focused.

A pull request should clearly state:

* what changed
* why it changed
* how it was tested
* which packaging or release behavior changed
* any deviation from PolyFi-Ranked’s conventions
* why that deviation is necessary for Android

Do not mix unrelated cleanup into a functional change.

## Completion Checklist

Before declaring work complete, verify:

* PolyFi-Ranked’s current instructions were inspected where relevant
* nested repository instructions were followed
* implementation matches this repository’s architecture
* Android-specific deviations are documented
* tests were added or updated
* relevant tests passed
* version declarations remain synchronized
* `CHANGELOG.md` was updated when required
* documentation was updated when required
* credentials and secrets are not exposed
* release artifacts are reproducible
* the final response names the checks actually run
* any checks that could not be run are identified honestly
