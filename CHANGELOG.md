Change Log
---
=======
### 6.1 (2020-06-12)

Fixed QP processing and display.

### 6.0 (2020-06-10) 

More Cryptography, Android Content API for Files

AES/Twofish end-to-end cryptogram (encrypted text message, unencrypted attachments).
Single word or whole block.

Attachment/message saving with Android content API.

Auto vacuum database to reduce size.

Checks for common network errors.

Improved message parsing.

Message datetime conversion to local device time, original is preserved.

Option to delete all messages, keeping account settings.

Patch for error: 5.1.3 Bad recipient address syntax.

### 5.0 (2020-05-24) 

Many new features and fixes.

Migrated to the AndroidX extra library.

Quoted-printable email and Encoded-word (RFC 2047) decoding with Apache Commons.

A WebView that displays emails in html, in offline mode.

Updated the internal SQLCipher database to v4.4.0.

Remowrked password dialog.

Mitigated Context leakages.

Open account drawer by pressing on background of app.

Added translations - French, German, Spanish.

Updated animations.

Beeping sound uses system message default.

Long-press on message thread offers the option for direct reply.

### 4.5 (2020-04-17)

Cert info with SHA-256.

### 4.4 (2020-04-10)

Patch for cert info crash.

### 4.3 (2019-10-11)

Spinning progress deletion fixes.

### 4.2 (2019-10-05)

Fixed encodings. Only text/plain /html now.

### 4.1 (2019-08-28)

Sort messages by sender.

### 4.0 (2018-12-01)

UI Update. Internal File Manager.

### 3.1 (2018-11-07)

Portuguese translation, UI tweaks for data leak prevention.

### 3.0 (2018-05-17)

Changes in application Activity are now saved and restored correctly.

Affects rotating screen portrait/landscape.

Security Alteration dialog updated.

Mailbox status and statistics dialog is now a menu item.

Server diagnostic tools fixed.

Server settings made easier.

Small UI fixes.

### 2.2 (2018-05-12)

Encoding and debugging updates. Updated SQLCipher to 3.5.9.

### 2.1 (2017-01-11)

PGP/MIME enhanced sign-check. Updated license text button.

### 2.0 (2017-01-01)

PGP/MIME, hostname checks.
## 2025-10-16
- Remove the feature flag now that the feature is fully rolled out

## 2025-10-18
- Support optional config file path via env var for easier deployment

## 2025-10-22
- Simplify the config merge logic so overrides are predictable

## 2025-10-24
- Support config reload without restart via SIGHUP or file watch

## 2025-10-30
- Handle the partial write case and retry the remaining bytes

## 2025-10-30
- Simplify the CLI by merging the two similar subcommands into one

## 2025-11-03
- Remove the temporary debug endpoint before the release

## 2025-11-05
- Remove obsolete workaround now that the upstream bug is fixed

## 2025-11-07
- Support optional config file path via env var for easier deployment

## 2025-11-09
- Update the deployment docs with the new environment variables

## 2025-11-11
- Simplify the CLI by merging the two similar subcommands into one

## 2025-11-11
- Handle edge case when the response body is empty but status is 200

## 2025-11-13
- Fix race condition in the cache that could return stale data under load

## 2025-11-17
- Refactor exports so the public API is clearer and easier to use

## 2025-11-25
- Simplify the main loop by extracting request handling into a dedicated function

## 2025-11-25
- Fix issue where empty input was not validated before passing to the parser

## 2025-11-25
- Support passing secrets via a separate file for security

## 2025-11-27
- Correct the logic that determined whether to use cache or not

## 2025-11-27
- Refactor exports so the public API is clearer and easier to use

## 2025-12-05
- Remove obsolete workaround now that the upstream bug is fixed

## 2025-12-09
- Clean up the commented-out code that was left from debugging

## 2025-12-15
- Add proper error handling for invalid config so the app doesn't crash on startup

## 2025-12-17
- Support passing options through the config file as well as CLI

## 2025-12-17
- Remove obsolete workaround now that the upstream bug is fixed

## 2025-12-17
- Implement proper backoff with jitter for the retry logic

## 2025-12-21
- Handle edge case when the response body is empty but status is 200

## 2025-12-31
- Handle the partial write case and retry the remaining bytes

## 2025-12-31
- Simplify the main loop by extracting request handling into a dedicated function

## 2025-12-31
- Simplify the config validation by using a declarative schema

## 2026-01-02
- Bump version to 1.2.0 and add changelog entry for the new features

## 2026-01-02
- Correct the timestamp format to use ISO 8601 for consistency

## 2026-01-06
- Improve performance by caching the result of the expensive lookup

## 2026-01-12
- Simplify the CLI by merging the two similar subcommands into one

## 2026-01-12
- Simplify the CLI by merging the two similar subcommands into one

## 2026-01-12
- Support both YAML and JSON config formats for flexibility

## 2026-01-14
- Simplify the config validation by using a declarative schema

## 2026-01-26
- Refactor the client to use async context manager for the session

## 2026-01-28
- Remove redundant check that was already covered by the validator

## 2026-02-01
- Remove hardcoded credentials and move to env-based configuration

## 2026-02-05
- Simplify the validation flow by reusing the same schema

## 2026-03-03
- Implement basic rate limiting to avoid overwhelming the downstream service

## 2026-03-07
- Fix the memory leak in the long-running worker process

## 2026-03-21
- Handle the duplicate key case by merging the values instead of failing

## 2026-03-23
- Implement retry logic for the API client when the remote returns 5xx

## 2026-03-31
- Correct the default so it matches what the documentation says

## 2026-04-04
- Support passing options through the config file as well as CLI

## 2026-04-06
- Improve the default config so it works out of the box for dev

## 2026-04-08
- Add integration test that covers the full flow from request to response

## 2026-04-10
- Remove redundant check that was already covered by the validator

## 2026-04-10
- Add a note in the README about the breaking change in 2.0

## 2026-04-20
- Correct the docstring to match the actual behavior of the function

## 2026-04-22
- Bump the version and tag the release in the repo

## 2026-04-22
- Improve the startup time by lazy-loading the heavy modules

## 2026-04-28
- Bump the version and tag the release in the repo

## 2026-04-28
- Correct typo in the error message shown when validation fails

## 2026-05-04
- Implement basic rate limiting to avoid overwhelming the downstream service

## 2026-05-08
- Bump minimum Python version to 3.10 and update type hints accordingly

## 2026-05-14
- Improve logging so we can trace requests through the pipeline in production

## 2026-05-18
- Implement a simple metrics endpoint for Prometheus scraping

## 2026-05-18
- Correct the comparison that was using the wrong operator

## 2026-05-20
- Remove the experimental feature that didn't make it into the release

## 2026-05-20
- Refactor config loading into a separate module for better testability

## 2026-05-20
- Correct typo in the error message shown when validation fails

## 2026-05-20
- Bump the tool version and update the pre-commit hook config

## 2026-05-24
- Fix the ordering of middleware so auth runs before the handler

## 2026-05-28
- Implement proper backoff with jitter for the retry logic

## 2026-06-01
- Handle connection reset by the peer without crashing the worker

## 2026-06-03
- Refactor exports so the public API is clearer and easier to use

## 2026-06-09
- Fix the test that was flaky due to reliance on system time

## 2026-06-11
- Support environment-specific overrides via separate config files

## 2026-06-17
- Handle edge case when the response body is empty but status is 200

## 2026-06-17
- Add a note in the README about the breaking change in 2.0

## 2026-06-19
- Fix race condition in the cache that could return stale data under load

## 2026-06-23
- Add integration test that covers the full flow from request to response

## 2026-06-23
- Fix the ordering of middleware so auth runs before the handler

## 2026-06-29
- Bump dependency to get the security fix for the reported CVE

## 2026-07-01
- Bump dependency to get the security fix for the reported CVE

## 2026-07-01
- Correct typo in the error message shown when validation fails

## 2026-07-01
- Improve performance by caching the result of the expensive lookup

## 2026-07-05
- Support optional config file path via env var for easier deployment

## 2026-07-05
- Correct the comparison that was using the wrong operator

## 2026-07-09
- Support both relative and absolute paths for the config file

## 2026-07-09
- Support environment-specific overrides via separate config files

## 2026-07-13
- Remove the deprecated wrapper and use the library API directly

## 2026-07-17
- Update the example config with all available options and comments

## 2026-07-19
- Handle timeout gracefully and return a clear error to the caller

## 2026-07-21
- Clean up the TODO comments that were already addressed

## 2026-07-23
- Refactor the helper to accept an optional callback for progress

## 2026-07-23
- Add a note in the README about the breaking change in 2.0

## 2026-07-23
- Improve the setup script to check for required tools before running

## 2026-07-27
- Support passing options through the config file as well as CLI

## 2026-07-27
- Clean up the formatting and run the linter on the changed files

## 2026-07-27
- Adjust log level for noisy messages that were filling the logs

## 2026-08-06
- Add a small delay between retries to avoid thundering herd

## 2026-08-10
- Implement a simple metrics endpoint for Prometheus scraping

## 2026-08-18
- Adjust the default concurrency limit based on load test results

## 2026-08-20
- Simplify the CLI by merging the two similar subcommands into one

## 2026-08-26
- Remove hardcoded credentials and move to env-based configuration

## 2026-09-01
- Refactor utils to use a single source of truth for default values

## 2026-09-01
- Handle connection reset by the peer without crashing the worker

## 2026-09-01
- Implement fallback to default value when config key is missing

## 2026-09-01
- Handle edge case when the response body is empty but status is 200

## 2026-09-03
- Update dependencies and resolve compatibility warning from pytest

## 2026-09-05
- Fix the off-by-one error in the date range iterator

## 2026-09-07
- Fix the encoding issue when reading config files with non-ASCII

## 2026-09-11
- Clean up the deprecated alias and point callers to the new name

## 2026-09-11
- Bump the version and tag the release in the repo
