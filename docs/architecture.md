# Architecture

Status: proposed; hardware validation required. Normative requirements use MUST. See [protocol](protocol.md), [integration](dji-integration.md) and [security](security.md).

## System boundary

```mermaid
flowchart TB
  subgraph Watch["Samsung Galaxy Watch (Wear OS)"]
    UI[Compose screens / rotary input]
    VM[ViewModel + StateFlow]
    WC[Watch session and MessageClient]
    UI --> VM --> WC
  end
  subgraph Phone["Samsung Android phone"]
    ML[WearableListenerService]
    C[Session and command coordinator]
    G[Readiness / safety policy]
    A[DroneAdapter interface]
    M[Mock adapter]
    J[DJI Fly adapter]
    X[AccessibilityService and selector engine]
    O[Observed state verifier]
    S[Local preferences and audit ring]
    ML --> C --> G --> A
    A --> M
    A --> J --> X
    X --> O --> J
    C --> S
    PUI[Setup activity / session status] --> C
  end
  WC <-->|Versioned command and response| ML
  X <-->|Visible UI only| DJI[Unmodified DJI Fly]
  DJI <-->|Vendor Wi-Fi link| NEO[DJI Neo 2]
```

The watch never talks to the drone directly. DJI Fly owns aircraft connectivity, flight behavior and all native protections. The companion is not a proxy for raw DJI network traffic. No ADB runtime dependency, private APIs, LLM, screen mirroring, camera permissions or telemetry ingestion.

## Proposed monorepo

```text
dronewrist/
  settings.gradle.kts
  build.gradle.kts
  gradle/libs.versions.toml
  gradlew
  gradlew.bat
  gradle/wrapper/
  app-phone/          Android application; setup UI, listener, coordinator
  app-wear/           Wear OS application; round-screen Compose UI
  core-protocol/      Pure Kotlin serialization and wire models
  core-domain/        Pure Kotlin policy, commands, state, adapter contract
  adapter-mock/       Fake drone state and injected failures
  adapter-dji-fly/    Android library; accessibility and verified recipes
  docs/
  .github/workflows/
```

App modules use the **same applicationId** (proposed `cr.marin.dronewrist`) and identical signing certificate on each device for Data Layer compatibility. Distinct namespaces, labels and manifests; use consistent debug suffix or none on both. Declare watch hardware feature in watch manifest and non-standalone metadata. Phone app has no watch-only feature. Separate build outputs. Use Kotlin DSL, version catalog, Gradle wrapper, Compose Material for Wear OS, Kotlin coroutines, kotlinx.serialization, AndroidX lifecycle and DataStore for preferences. Start with manual dependency injection; no database unless persistent journal requirements justify one. Pin tested dependency versions, no dynamic versions. Proposed minSdk watch API 30 (Wear OS 3), phone API 31; compile and target latest stable supported by the selected toolchain at implementation. Verify actual physical watch OS support.

## Responsibilities

| Module | Responsibilities |
|---|---|
| app-wear | Capability discovery, chosen peer, session handshake, command confirmation, UI and haptics |
| app-phone | Setup, explicit session activation, node authorization, command intake and serial execution |
| core-protocol | Strict bounded UTF-8 JSON, schema versioning, commands/results, compatibility |
| core-domain | Pure state transitions, allowlist, validation, adapter abstraction |
| adapter-mock | Deterministic fake data and fault injection, clearly labeled simulation |
| adapter-dji-fly | Android-specific package checks, selector recipes, read-back verification |

### Adapter boundary (illustrative Kotlin)

```kotlin
interface DroneAdapter {
    suspend fun capabilities(): CapabilitySnapshot
    suspend fun observe(): ObservedState
    suspend fun execute(command: ConfigCommand, expectedRevision: Long): AdapterResult
}
```

Define sealed command/result types and explicit unsupported/unknown states in core-domain. Never expose arbitrary tap, shell, intent, network or raw UI commands through the protocol. Each configuration action must be implemented through a tested recipe. Keep Android framework classes out of pure Kotlin modules. Adapter returns evidence level (UI observed or aircraft confirmed only when independently documented and verified), mode and parameter snapshot, revision, time, failure reason. It may not claim aircraft confirmation from a selected button.

## Transport

Use Google Play services Wearable API, CapabilityClient for discovery (phone capability `dronewrist_phone_v1`), NodeClient for nearby status, MessageClient for command/result traffic. Use WearableListenerService for reception, filter exact paths; service dispatches to a process-owned coordinator, not a blocking callback. The phone sends replies to the authenticated originating node only. Keep one explicitly authorized watch and one active phone. Same package and signature required; verify release and debug APK pairs. Data Layer is not guaranteed Bluetooth-only; restrict execution to nearby peer and test with internet disabled while phone joins DJI Wi-Fi. Do not queue flight-related actions in DataClient or WorkManager. No external backend.

## Session state

```mermaid
stateDiagram-v2
  [*] --> Disconnected
  Disconnected --> SetupRequired: Peer discovered
  SetupRequired --> Ready: User arms session and all checks pass
  Ready --> Executing: Valid configuration request
  Executing --> Ready: Read-back verified
  Executing --> Blocked: Timeout or uncertain state
  Ready --> Blocked: Lock or foreground lost
  Blocked --> Ready: Explicit rearm and fresh observation
  Ready --> Disconnected: Link lost or session ended
  Executing --> Disconnected: Link lost
  Blocked --> Disconnected: Session ended
```

Readiness requires authorized nearby peer, supported protocol, session active, screen interactive, device unlocked, expected DJI window active, validated DJI build/device configuration, connected aircraft indication and positively known stationary/not-flying state. If any required signal is not reliably observable, real mutations remain disabled. Read-only diagnostics and mock mode can still work. Recheck readiness immediately before every UI interaction; unexpected state cancels remaining steps. Never compensate by applying inverse or additional actions automatically.

## Android lifecycle

- Phone user opens setup, grants accessibility via OS Settings, explicitly starts session, opens DJI Fly and connects aircraft through DJI.
- System-bound accessibility service reports liveness. Listener can receive while app UI is absent, but receipt does not imply authority or a usable DJI window.
- Avoid background activity launch as a dependency. Show user-visible handoff notification if permitted; user opens DJI Fly manually. Never dismiss secure keyguard or simulate credentials.
- Do not assume foreground service makes third-party UI accessible. If a foreground service is later justified, document correct service type, permissions and user-initiated launch rules. No polling to keep DJI active.
- Phone process death invalidates session; keep only non-sensitive settings and recent dedup records if necessary; a new session requires explicit activation. Screen-off or locked phone denies execution. For optional attended setup, user may adjust normal display timeout and keep phone visible; no insecure lock bypass.
- Watch UI uses StateFlow and lifecycle-aware collection. On resume refresh status; show stale/unknown rather than prior green state. Use monotonic age locally.

## Sequence: verified configuration

```mermaid
sequenceDiagram
  actor U as Operator
  participant W as Watch
  participant P as Phone coordinator
  participant A as DJI adapter
  participant F as DJI Fly
  U->>W: Select Follow and confirm
  W->>P: CONFIGURE (id, session, revision, ttl)
  P->>P: Validate peer, session, readiness and command
  P-->>W: ACCEPTED
  P->>A: Execute validated configuration
  A->>F: Observe and select verified mode control
  F-->>A: Updated visible UI
  A->>F: Re-read expected state
  alt Read-back matches
    A-->>P: Verified UI state
    P-->>W: RESULT APPLIED_UI
    W-->>U: Follow configured; start on phone
  else Unexpected state or timeout
    A-->>P: Unknown or rejected
    P-->>W: RESULT FAILED / UNKNOWN
    W-->>U: Check DJI Fly; no automatic retry
  end
```

## References

[Data Layer overview](https://developer.android.com/training/wearables/data/overview), [client types](https://developer.android.com/training/wearables/data/client-types), [device discovery](https://developer.android.com/training/wearables/data/discover-devices), [AccessibilityService](https://developer.android.com/reference/android/accessibilityservice/AccessibilityService), [background activity launch](https://developer.android.com/guide/components/activities/secure-bal), [keyguard](https://developer.android.com/reference/android/app/KeyguardManager).
