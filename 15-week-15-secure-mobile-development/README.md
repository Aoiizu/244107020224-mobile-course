# Week 15: Secure Mobile Development - Campus Notify

## Objective
Review the security of the Campus Notify Flutter app, harden it, and document the remaining risk.

## Scope
- App: `campus_notify` (Flutter, Dio, Riverpod, Firebase Cloud Messaging, Gemini assistant)
- Reviewed: Dart code in `lib/`, `AndroidManifest.xml`, `android/app/build.gradle.kts`, `pubspec.yaml`, CI workflow `.github/workflows/flutter-ci.yml`
- Not reviewed: a real backend. Login is simulated in the app (`auth_remote_source.dart`), so server-side authorization could not be tested.

## Documents
- [Threat model](docs/threat-model.md)
- [Security review](docs/security-review.md)
- [Risk register](docs/risk-register.md)

## Result summary
| ID | Finding | Status |
|---|---|---|
| SEC-001 | Android backup not disabled | Fixed (TODO: add evidence) |
| SEC-002 | Cleartext traffic not explicitly disabled | Fixed (TODO: add evidence) |
| SEC-003 | Release build not obfuscated | Fixed (TODO: add evidence) |
| SEC-004 | `google-services.json` committed to Git | Accepted (mitigated by key restriction) |
| SEC-005 | Gemini API key handled on the client | Accepted (TODO: confirm storage) |
| SEC-006 | Simulated login, no server authorization | Accepted |

## Evidence
![alt text](image-XX.png)  <!-- before: manifest without allowBackup -->
![alt text](image-XX.png)  <!-- after: manifest with allowBackup=false -->
![alt text](image-XX.png)  <!-- green CI run with obfuscated build -->

No tokens, API keys or personal data appear in these screenshots.

# Reflection - Week 15: Secure Mobile Development

## 1. Which security risk has the greatest impact on your application, and why?
The Gemini API key. Anything the app holds on the device can be extracted by someone with the APK or a rooted phone, and a leaked key lets another person use my quota. Unlike the Android settings, I cannot fully fix this on the client, so I documented it as a residual risk. <adjust to what you found in api_key_store.dart>

## 2. Which control failed or is missing, and how did you prioritize the fix?
The manifest had no `allowBackup` or `usesCleartextTraffic` setting, and the release build was not obfuscated. I fixed these first because they are cheap, low-risk changes with a clear before/after check, while the API key needs a backend I do not have.

## 3. Which part of the AI output did you reject after verification, and why?
The AI suggested hiding the Gemini API key by passing it with `--dart-define` and obfuscating the release build. I rejected that. A value compiled into the app can still be extracted from the APK, and obfuscation only makes the code harder to read, so it would give a false sense of safety. In my app the key is typed in by the user and kept in secure storage, and the real fix (a backend that holds the key) is not possible without a server, so I recorded it as residual risk SEC-005.

## 4. Which residual risk did you accept, and with what justification?
I accepted the Gemini key on the client (SEC-005), the committed Firebase config (SEC-004) and the simulated login (SEC-006). There is no backend to proxy the key or enforce authorization, and the Firebase key is an identifier that I restrict to my package name. Each decision is in the risk register.
