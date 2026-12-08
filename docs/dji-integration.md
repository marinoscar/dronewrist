# DJI Fly integration: hardware discovery and adapter design

## Facts and assumptions

DJI Neo 2 supports mobile-app control via DJI Fly and Wi-Fi; DJI advertises Follow, Cycling Follow and other shooting modes. This does not establish that DJI exposes them as accessibility nodes, an Android intent, or a supported third-party SDK. The initial implementation must treat those integrations as unverified. Do not confuse Apple Watch support with an Android API contract. Use the official DJI Fly APK, installed independently by the owner. Do not bundle, patch or re-sign it.

References: [DJI Neo 2](https://www.dji.com/neo-2), [DJI downloads](https://www.dji.com/neo-2/downloads), [DJI mobile SDK](https://developer.dji.com/mobile-sdk/).

## Stage 0: feasibility probe (no flight)

Required owner hardware: Galaxy Z Fold7, target Galaxy Watch, Neo 2. Perform on stationary aircraft with safe preparation per DJI instructions. Do not arm motors or initiate autonomous flight. First validate on a harmless mock app. Record exact phone Android/One UI, watch model and Wear OS version, DJI app versionName/versionCode, aircraft firmware, language, display density, folded/unfolded posture, connection mode and any accessories.

Use ADB on an authorized development device for diagnostic inspection only. Commands are development tools, never production runtime dependencies:

```sh
adb devices -l
adb -s PHONE_SERIAL shell pm list packages | grep -i dji
adb -s PHONE_SERIAL shell dumpsys package VERIFIED_DJI_PACKAGE
adb -s PHONE_SERIAL shell uiautomator dump /sdcard/dronewrist-probe.xml
adb -s PHONE_SERIAL pull /sdcard/dronewrist-probe.xml ./probe.xml
adb -s PHONE_SERIAL shell rm /sdcard/dronewrist-probe.xml
```

Replace placeholders with values discovered from the actual device. Do not commit raw UI dumps, credentials, location or personal identifiers. UI Automator evidence is preliminary; verify independently using the production AccessibilityService, which can expose different trees. Do not automate access to system settings or passwords.

### Probe matrix

| Probe | Passing evidence |
|---|---|
| A: DJI package identity | Actual package, version and trusted signing identity recorded |
| B: active window | Accessibility root identifies correct package and expected screen |
| C: mode control | Follow control has unique, stable semantic locator; action and readback are observable |
| D: configuration | Allowed values, current setting and confirmation can be read reliably |
| E: connection / grounded state | Observable, reliable positive signals distinguish connected and not flying from unknown |
| F: foreground & screen | Interactive unlocked app works; lock and screen-off fail closed |
| G: Fold7 posture | Folded and unfolded layouts independently tested or unsupported posture blocked |
| H: local link | Watch exchanges messages with phone connected to Neo 2 Wi-Fi, internet disabled |
| I: process lifecycle | App switch, lock, interruptions, service restart and permission revocation deny mutations |

If the mode controls, grounded state or confirmation are not reliably observable, stop real mutations and document a no-go. A readable UI label alone does not establish aircraft state. An alternative supported DJI interface can be evaluated separately; never fall back to blind tapping or private protocol emulation. If readback works but no grounded signal is available, offer only mock/read-only mode and manual handoff.

## Adapter implementation

```mermaid
flowchart TD
  Q[Configuration request] --> B{Known build and profile?}
  B -->|No| STOP[Reject]
  B -->|Yes| S{Foreground + unlocked + connected + stationary?}
  S -->|No or unknown| STOP
  S -->|Yes| R[Refresh expected screen signature]
  R --> N{Exactly one verified semantic node?}
  N -->|No| STOP
  N -->|Yes| A[Invoke allowlisted configuration action]
  A --> O[Wait for relevant event and fresh tree]
  O --> V{Expected state observed?}
  V -->|Yes| MORE{More requested settings?}
  MORE -->|Yes| S
  MORE -->|No| OK[Report UI verified]
  V -->|No| U[Report unknown or partial; block session]
```

Use packageNames allowlist in service metadata after discovering the real DJI package. Declare canRetrieveWindowContent, appropriate event types and report view IDs when available. Service must be explicitly enabled by the user; do not mark as an accessibility aid if it is not one. Use system-bound lifecycle and narrow in-memory UI observations. Never request gestures in initial build unless a reviewed future design establishes a safe need.

Selector engine priority: exact resource ID + expected class/role + ancestor context; then exact content description or localized text with screen and ancestor constraints. Require unique visible enabled node, correct window/package, expected action semantics. Re-resolve live node immediately before performAction(ACTION_CLICK). Do not retain stale AccessibilityNodeInfo. Event-driven bounded waits with fresh readback; no fixed sleeps as correctness mechanism. No absolute coordinates or guessed controls. Unexpected modal, prompt, keyboard, warning, update screen, missing resource or ambiguous node => abort without dismissing anything.

Maintain compatibility profiles keyed by validated DJI version, firmware where observable, locale, device form factor and screen signatures. Validate firmware through owner-attested compatibility record if unavailable in UI, and require revalidation after a change. Version upgrade invalidates profile until tested. Version-controlled fixtures must be synthetic/redacted.

Proposed profile fields: profileId, packageName, packageVersionCode, signingCertSha256, supported firmware range (initially exact), locale, posture, observed screen signatures, capabilities, selectors, allowed transition graph, expected postconditions, verification deadline. Do not invent actual selector values; populate from recorded observations. Each action recipe includes preconditions, bounded sequence, per-step guard, postconditions and no automatic retry. Configuration only, never controls that could start flight.

## Locked-screen research

Phone-in-pocket operation is a product goal, not a guaranteed feature. Test separately:
- unlocked + DJI foreground + interactive screen;
- unlocked but DJI background;
- display off;
- secure keyguard locked;
- phone in normal attended setup with display timeout adjusted by owner.

Document exact behavior. The MVP refuses the last three unsafe/unavailable UI states (background, screen off, locked). No password handling, keyguard bypass, hidden virtual displays, disabling device security, or automatic reopening DJI from background. A later supported DJI API could make screen-off control possible; require fresh architectural review and hardware evidence.

## Evidence record

Create docs/compatibility/<profile-id>.md after owner hardware testing, with sanitized evidence, supported commands and parameter values, unsupported states, known limitations, test IDs, date, tester, and go/no-go. Until then no real-hardware support claims. Every supported mode needs its own evidence.
