# Security, privacy and flight safety

DroneWrist is a configuration convenience application, not a certified flight controller, emergency stop, aircraft status authority or replacement for DJI's controls. Fail closed. Do not weaken DJI or Android protections.

## Threat model

```mermaid
flowchart LR
  W[Authorized watch] -->|Bound session and command| G[Phone trust boundary]
  X[Other node / stale message] --> G
  G -->|Reject untrusted or stale| R[No UI side effect]
  G -->|Validated allowlisted config| A[DJI UI adapter]
  A -->|Only exact DJI screen| F[DJI Fly]
  Z[Unexpected window / lock / warning] --> A
  A -->|Uncertain state| B[Block and native handoff]
```

| Risk | Mitigation |
|---|---|
| Unauthorized paired device | Same package/signature, explicit peer authorization, nearby check, random session ID, revoke |
| Replay or duplicate | Expiry, revision, dedup journal, no retry or offline queue |
| Wrong application/window | Exact verified package identity, unique screen signature, pre-action recheck |
| Unexpected flight initiation | Explicit config-only allowlist; verified controls that cannot initiate flight; require grounded state |
| In-flight/disconnected/unknown state | Reject; no automatic recovery action |
| Permission abuse | Narrow accessibility scope, no unrelated content capture, no generic remote control |
| App update changes controls | Unknown version/profile blocks execution |
| Data leakage | Local-only app storage, no uploads, no screenshots/video, sanitized bounded audit |
| Loss of phone/watch link | Disable wrist actions; do not promise aircraft response; rely on DJI's native behavior |
| Accidental touch | Explicit review and confirm, no gestures/hotkeys/complications causing actions |

## Required permissions and boundaries

Phone: user-enabled AccessibilityService using BIND_ACCESSIBILITY_SERVICE in service declaration, metadata with limited window access. WearableListenerService configured for exact protocol paths. Package visibility query for actual DJI app only if needed. Notification permission only if optional user-visible handoff notifications are implemented. No camera, microphone, precise location, contacts, broad storage, overlay, root, shell or unrestricted package visibility. Data Layer may use system Bluetooth/Wi-Fi/cloud transport; app implements no custom internet endpoint. Review merged manifests and library permissions. Watch uses standard Wear OS connectivity via Play services, not custom BLE scanning.

For sideloading, Android can require explicit restricted-settings approval for accessibility; Samsung security configuration can prevent installation or access. Explain sensitive permission and respect OS restrictions. Do not instruct users to bypass managed-device policy or Advanced Protection. [Android restricted settings](https://support.google.com/android/answer/12623953).

## Runtime rules

- Every mutation requires a foreground, interactive, unlocked phone, verified DJI app/window and connected, positively grounded aircraft state, valid profile, valid authorized nearby peer and active session.
- Recheck before each action. Any uncertainty blocks remaining steps. No automatic rollback: it could introduce another unintended action.
- Never start takeoff, land, emergency stop, change flight mode in flight, issue joystick controls, override geofence, suppress safety warnings, or manipulate DJI connection-loss behavior.
- Watch clearly displays UI verification versus actual aircraft state. A successful API return is not readback. Timeout means unknown, not safe to retry.
- Operator must retain DJI native controls and line of sight and comply with applicable aviation rules. Do not use while cycling or moving in a way that distracts the operator; stop safely before interacting. Future airborne functionality requires independent safety review, supported interfaces and controlled tests.

## Privacy and diagnostics

Store preferences and authorized peer metadata in app-private storage. Use bounded local logs (proposed 200 entries) with timestamp, request ID, abstract operation, error code, version and duration. Never log full accessibility trees, frame images, location, accounts, credentials, raw device identifiers or arbitrary UI text. Explicit export only, preview/redact, provide delete action. Session state and mutation journal are ephemeral. Sign release APKs consistently; do not commit keystores or secrets. No auto-update of DJI, profile downloads or remotely editable automation rules.

## Release gates

Unit tests for every guard, replay and duplicate; manifest review; unauthorized peer and process death tests; real hardware tests in stationary configuration; documented no-go if evidence insufficient. Mock UI clearly labeled. No claims of flight safety certification. Owner approval required before any future airborne feature.
