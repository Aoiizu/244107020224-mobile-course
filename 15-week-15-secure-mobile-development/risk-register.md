# Risk Register - Campus Notify

| ID | Risk | Initial | Status | Residual | Decision and justification |
|---|---|---|---|---|---|
| SEC-001 | App data copied through Android backup | Medium | Fixed | Low | `allowBackup="false"` set; verified in the manifest. |
| SEC-002 | Plain HTTP traffic allowed by configuration | Medium | Fixed | Low | `usesCleartextTraffic="false"` set explicitly. |
| SEC-003 | Release build easy to reverse engineer | Medium | Fixed | Medium | Obfuscation reduces readability but is not encryption. Symbols are kept in `build/symbols` for stack traces. |
| SEC-004 | Firebase config in public repository | Medium | Accepted | Low | The CI build needs the file. The API key is restricted to the app package name in Google Cloud. |
| SEC-005 | Gemini API key extractable from the client | High | Accepted | High | No backend is available to proxy the key. Mitigations: secure storage, no logging, usage quota. Revisit if a backend becomes available. |
| SEC-006 | Simulated login, no server authorization | Medium | Accepted | Medium | The project has no real backend. Server-side authorization is outside the scope of this coursework app. |
| SEC-007 | Release build signed without a production keystore | Medium | Accepted | Medium | The CI build is for testing only and is not published. A restricted release workflow with GitHub Secrets would be needed before publishing. |
| SEC-008 | `integration_test` is not run in CI | Low | Accepted | Low | Needs a device or emulator. Run manually before release. |

## Review notes
- Residual risk is the risk remaining after the control. "Accepted" means the risk was understood and consciously kept.
- Revisit this register when a backend is added or before any Play Store release.
