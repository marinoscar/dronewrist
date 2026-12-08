# Product and UX requirements

## Target experience

As a DJI Neo 2 owner using a Samsung Galaxy Watch, I want to select Follow or another DJI shooting mode and configure the available settings from my wrist without watching a video feed. I want clear confirmation and an honest indication when the phone must be used.

First release focuses on modern Galaxy Watch (Wear OS powered by Samsung) and the Galaxy Z Fold7. Not Tizen, Apple Watch, or generic Android watches as release targets. No camera controls or streaming. Exact Galaxy Watch model is not yet specified.

## Priorities

| ID | Capability | Priority / qualification |
|---|---|---|
| P01 | Discover paired phone, authorize watch | P0 |
| P02 | Read session status and readiness | P0 |
| P03 | Select Follow and read back mode | P0, hardware gate |
| P04 | Configure Follow distance/height or other exposed settings | P0 if verified; no fabricated values |
| P05 | Select Cycling Follow | P1, gated by compatibility evidence |
| P06 | Spotlight, Circle, Dronie, Rocket, SelfieShot | P1 candidates, individually gated |
| P07 | Display connected/model/battery if trustworthy | P2; omit unknown values |
| P08 | Phone-in-pocket usage | Research; not assured |
| P09 | Start/stop autonomous shooting, pause or land | Deferred; separate safety review |
| P10 | Manual controls, video, camera controls, direct DJI protocol | Out of scope |

DJI advertises multiple intelligent shooting modes for mobile or palm control, but modes can vary by firmware, region, state and controller configuration. Treat a shooting mode as distinct from aircraft Normal/Sport/etc. Never offer unsupported options. [DJI product reference](https://store.dji.com/sg/product/dji-neo-2).

## Watch screens

Use Wear OS Material components, round safe area, scaling lazy column, readable labels, touch targets at least 48dp where feasible, rotary scrolling where supported, accessible semantics, dynamic text and haptics. Do not require color to distinguish status. No complication, tile, voice activation or automatic actions in MVP.

```mermaid
flowchart TD
  L[Launch] --> Q{Peer and session ready?}
  Q -->|No| S[Setup or blocked screen]
  S --> R[Refresh status]
  R --> Q
  Q -->|Yes| H[Home: status + modes]
  H --> M[Mode list]
  M --> C[Mode settings]
  C --> V[Review selection]
  V -->|Confirm| E[Applying]
  V -->|Cancel| C
  E -->|Verified UI| K[Configured: start in DJI Fly]
  E -->|Failure or uncertainty| F[Check phone / blocked]
  K --> H
  F --> R
```

| Screen | Contents / behavior |
|---|---|
| Setup | Install phone app, pair via Galaxy Wearable, grant permission on phone, authorize peer |
| Home | Phone link, active session, DJI status, readiness reason, Modes, Refresh |
| Modes | Only capabilities reported by validated adapter; Follow first |
| Configure | Supported named values, current value if known, Apply; no default guessed setting |
| Review | Mode and changed parameters; explicitly says configuration only |
| Applying | Progress, timeout; Back does not guarantee cancellation of already executed action |
| Result | UI-verified outcome or unknown; haptic distinguishes success from failure; native phone handoff |
| Blocked | Plain-language reason and recovery instruction; no automatic action |

Illustrative round-screen layout (not actual DJI labels):

```text
      .---------------.
    /   DRONEWRIST     \
   |  Phone nearby      |
   |  Ready to configure|
   |  [ Follow       > ]|
   |  [ Cycling      > ]|
    \   Check phone    /
      '---------------'

      .---------------.
    /      FOLLOW      \
   | Distance: current  |
   | [ supported values]|
   | Height: current    |
   | [ Review changes ] |
    \    Back          /
      '---------------'
```

## Phone setup experience

1. Install official DJI Fly separately from DJI and DroneWrist phone APK.
2. Pair watch normally and install corresponding watch APK.
3. Review and explicitly enable DroneWrist accessibility service; explain that this grants UI observation and control.
4. Authorize one watch via matching short code displayed on phone and watch; confirm on phone.
5. Run mock test; record version compatibility; connect Neo 2 manually in mobile-app control mode.
6. Start a user-attended session, open DJI Fly, leave screen unlocked/interactive.
7. End session from phone or watch; disable service if desired. No commands persist across session termination.

## Acceptance

- No watch command before authorization or readiness.
- Unsupported parameters never appear as editable.
- Confirmation describes actual selected mode, never says drone is following unless independently validated in later scope.
- When phone locks, disconnects or DJI changes screen, watch displays blocked or stale state with clear recovery.
- All core flows fit round Samsung watch hardware and work without an internet connection in the validated nearby configuration.
- No action fires from scrolling, screen wake, reconnection or duplicated command.
- One user can complete configuration with one explicit review on watch; takeoff remains in DJI Fly.
