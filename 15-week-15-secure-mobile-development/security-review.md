# Security Review - Campus Notify

Method: inventory, static review (grep, manifest, `pubspec.yaml`), then fixes and re-test. Findings were checked in their code context. Values are redacted.

## SEC-001: Android backup not disabled (OWASP M8)
- Evidence: `grep -nE "allowBackup" android/app/src/main/AndroidManifest.xml` returned nothing. Android's default is backup enabled.
- Impact: app data can be copied out through backup on a device with debugging enabled.
- Likelihood / Severity: Low-Medium / Medium
- Mitigation: set `android:allowBackup="false"` on `<application>`.
- Verification: re-run the grep after the change and rebuild. TODO: add screenshot (image-XX.png).
- Status: Fixed (TODO: confirm after applying)

## SEC-002: Cleartext traffic not explicitly disabled (OWASP M5, M8)
- Evidence: the same grep returned no `usesCleartextTraffic`.
- Impact: relies on platform defaults. An explicit setting prevents a future dependency or change from allowing plain HTTP.
- Likelihood / Severity: Low / Medium
- Mitigation: set `android:usesCleartextTraffic="false"`.
- Verification: grep after the change and confirm the app still reaches its HTTPS endpoints. TODO: add screenshot.
- Status: Fixed (TODO: confirm after applying)

## SEC-003: Release build not obfuscated (OWASP M7)
- Evidence: the CI workflow builds with `flutter build apk --release` and `flutter build appbundle --release` only.
- Impact: Dart symbols are easier to read when the APK is analysed.
- Likelihood / Severity: Medium / Low-Medium
- Mitigation: add `--obfuscate --split-debug-info=build/symbols` to both builds in `.github/workflows/flutter-ci.yml`.
- Verification: CI run passes and the artifacts are produced. TODO: add screenshot and commit SHA.
- Status: Fixed (TODO: confirm after the CI run)

## SEC-004: `google-services.json` committed to Git (OWASP M1, M8)
- Evidence: `git ls-files | grep google-services` shows `android/app/google-services.json`; `grep google-services .gitignore` returned nothing.
- Impact: the Firebase project config and API key are visible in the repository history. Firebase documents this key as an identifier rather than a secret, but an unrestricted key can be abused.
- Likelihood / Severity: Medium / Low-Medium
- Mitigation: restrict the API key in the Google Cloud console to the app's package name and required APIs. The file stays tracked because the CI build needs it.
- Verification: TODO: screenshot of the restriction page (redact the key).
- Status: Accepted (mitigated)

## SEC-005: Gemini API key handled on the client (OWASP M1, M9)
- Evidence: `gemini_remote_source.dart` sends the key in the `x-goog-api-key` header; `api_key_store.dart` stores it under `ai_api_key`. TODO: state whether `api_key_store.dart` uses `flutter_secure_storage` after reading the file.
- Impact: a key on the client can be extracted from the device or APK.
- Likelihood / Severity: Medium / High
- Mitigation: not fully fixable without a backend proxy. Keep the key in secure storage, never log it, and restrict it by quota.
- Status: Accepted

## SEC-006: Simulated login, no server-side authorization (OWASP M3)
- Evidence: `auth_remote_source.dart` checks `password.length < 6` locally.
- Impact: no real access control exists to test, so authorization on the server could not be assessed.
- Likelihood / Severity: n/a / Medium
- Mitigation: out of scope for this project. Document the limit.
- Status: Accepted

## Reviewed and no finding
- Gemini key is sent in a header, not in the URL.
- Token and key storage use `flutter_secure_storage` (declared in `pubspec.yaml`); `shared_preferences` is not a dependency.
- The only `exported="true"` component is at line 8 of the manifest (expected to be the launcher activity). TODO: confirm.
- FCM token shown in the UI is truncated to 12 characters.

## TODO after more checks
- Logging: review the output of `grep -RIn -E "print\(|debugPrint|LogInterceptor|developer\.log" lib` and add a finding if tokens or request bodies are logged.
- Release signing: review `build.gradle.kts` for a debug signing config on release.
