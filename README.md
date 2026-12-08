# DroneWrist

**Control your drone from your wrist.**

Samsung Galaxy Watch-first companion for the DJI Neo 2. DroneWrist is an independent, experimental project, not affiliated with DJI, Samsung or Google. It is not a flight controller.

## Product vision

Select and configure DJI intelligent shooting modes from a Galaxy Watch, especially Follow and Cycling Follow, through the official, unmodified DJI Fly Android APK installed on a paired Samsung phone. No video feed, camera streaming, cloud backend, account system, root access, or modification of DJI Fly.

First hardware target: Galaxy Watch4 or newer running Wear OS powered by Samsung, Galaxy Z Fold7, DJI Neo 2 in mobile-app Wi-Fi control mode. Exact watch model, OS, DJI Fly build and firmware must be recorded before declaring support. Older Tizen watches, iPhone, other drones and RC-connected flight are not in initial scope.

**Status: design only.** No working DJI integration or locked-screen control has yet been demonstrated.

```mermaid
flowchart LR
    U[Operator] --> W[Galaxy Watch / Wear OS app]
    W <-->|Nearby Data Layer messages| P[Android companion APK]
    P <-->|Verified UI actions and observations| F[Official DJI Fly APK]
    F <-->|DJI mobile app Wi-Fi| D[DJI Neo 2]
    U -. Native fallback .-> F
```

## MVP

- Pair and authorize a watch; show connectivity and readiness.
- Discover the actual DJI Fly mode controls on the target device.
- Select Follow and configure supported parameters without starting flight.
- Add Cycling Follow and other verified shooting modes after the first vertical slice.
- Confirm each setting by reading back the observed DJI Fly state; distinguish UI confirmation from aircraft confirmation.
- Reject commands if phone is locked, screen is off, DJI Fly is not foreground, app version is unverified, connection is unavailable, or state is uncertain.
- Explicit phone handoff for starting flight and recovery; no automated takeoff, landing, joystick, emergency control, or in-flight mode change in the MVP.

The long-term target is pocketed-phone operation; secure lock-screen operation is an unresolved feasibility gate, not a promised feature. A user may need to keep the phone unlocked and DJI Fly visible for the first release.

## Engineering documentation

| Document | Purpose |
|---|---|
| [Architecture](docs/architecture.md) | Modules, interfaces, diagrams, Android and Wear OS implementation |
| [Product and UX](docs/product.md) | Scope, watch screens, flows and acceptance criteria |
| [Protocol](docs/protocol.md) | Wire messages, command lifecycle, state and failure handling |
| [DJI integration](docs/dji-integration.md) | Feasibility experiments, selector recipes, compatibility gates |
| [Security and flight safety](docs/security.md) | Threat model, permissions, fail-closed behavior |
| [Build and test](docs/build-and-test.md) | Toolchain, sideloading, tests, release evidence |
| [Implementation roadmap](docs/roadmap.md) | Claude Code-ready phased backlog and exit gates |
| [CLAUDE.md](CLAUDE.md) | Repository instructions for coding agents |

## Design choices

Kotlin, Compose for Wear OS, native Android companion, Kotlin coroutines, kotlinx.serialization, Google Play services Wearable Data Layer, versioned deterministic DJI UI adapter and mock adapter. Same application ID and signing certificate on phone and watch; separate APKs. No project-operated server. Data Layer may use Google infrastructure depending on connectivity; restrict command routing to an authorized nearby node and validate offline behavior.

Start with the mock adapter and a stationary, non-flight hardware probe. Never assume that an Android accessibility action returned true means that an aircraft changed state.

## References

- [Samsung Galaxy Watch development](https://developer.samsung.com/sdp/blog/en/2024/04/30/connect-galaxy-watch-to-android-studio-over-wi-fi)
- [Wear OS Data Layer](https://developer.android.com/training/wearables/data/overview)
- [Android AccessibilityService](https://developer.android.com/reference/android/accessibilityservice/AccessibilityService)
- [DJI Neo 2 product](https://www.dji.com/neo-2)

Documentation is a proposed design, not certification or a claim of DJI API support. Choose a software license explicitly before distributing releases.
