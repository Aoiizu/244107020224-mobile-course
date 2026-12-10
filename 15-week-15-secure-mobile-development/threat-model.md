# Threat Model - Campus Notify

## What are we protecting?
Session tokens, the Gemini API key, user login credentials, the FCM device token, and the integrity of campus announcements.

## Who might misuse it?
- Someone with physical access to a lost or rooted phone
- An attacker on a public Wi-Fi network
- Anyone who obtains the APK and inspects it
- Third-party packages in the supply chain

## Assets, threats and controls
| # | Asset | Threat | Attack path | Existing control | Initial risk |
|---|---|---|---|---|---|
| 1 | Access/refresh tokens | Theft from device | Local storage, backup | `flutter_secure_storage` (TODO: confirm in `token_store.dart`) | Medium |
| 2 | Gemini API key | Extraction and quota abuse | APK inspection, device storage | Sent in `x-goog-api-key` header, not in the URL (TODO: confirm storage in `api_key_store.dart`) | High |
| 3 | Login credentials | Interception or logging | Network, logs | Password only passed to the login call; HTTPS expected | Medium |
| 4 | FCM device token | Disclosure | Screen, logs | UI shows only the first 12 characters | Low |
| 5 | Announcement data | Tampering in transit | Network | HTTPS | Low |
| 6 | App data on device | Copy through backup | `adb backup`, cloud backup | None (Android default is on) | Medium |
| 7 | Release build | Reverse engineering | APK decompile | None before this review | Medium |
| 8 | Firebase config (`google-services.json`) | Misuse of the Firebase API key | Public repo | Not in `.gitignore` | Medium |

## Out of scope
The campus backend. Login is simulated in the app, so authorization checks, rate limiting and token revocation on the server could not be tested.

## Risk prioritisation
Highest first: Gemini API key (2), then backup and release hardening (6, 7), then the Firebase config (8). The Gemini key cannot be fully fixed on the client, so it is documented as an accepted residual risk.
