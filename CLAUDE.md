# Claude Code instructions — DroneWrist

This repository starts as documentation, not an implementation. Read README and all docs before changing code. Treat [roadmap](docs/roadmap.md) as the backlog, [architecture](docs/architecture.md) and [protocol](docs/protocol.md) as technical contracts, and [security](docs/security.md) as non-negotiable requirements.

## Objective

Build a Samsung Galaxy Watch-first Wear OS application and a paired Android companion for configuring DJI Neo 2 intelligent shooting modes through the official DJI Fly APK. Follow is the first target. Do not add camera feed, camera controls, video streaming, backend, iOS, Tizen or direct flight control.

## Work order

1. Audit current repository and toolchain. Implement E0 with both APK modules and pinned stable dependencies. Shared applicationId and certificate are mandatory for Data Layer.
2. Implement E1 pure Kotlin domain/protocol and mock adapter with tests. Use structured concurrency and deterministic clock/test doubles.
3. Implement E2 full watch/phone mock workflow. Prioritize round Samsung Galaxy Watch UX. Validate on emulator and request owner physical smoke test where necessary.
4. Create diagnostic-only hardware probe for E3. Do not fabricate DJI package identity, resource IDs, screen hierarchy, capabilities, firmware compatibility or successful tests. Record real observations with redaction.
5. Only enable real configuration recipes after E3 gate is met. Unknown build/state/lock/foreground => fail closed. No automatic retries, raw tap endpoints or coordinate guessing. All flight initiation remains native DJI.
6. Add modes and deployment polish only as documented; keep compatibility and limitations current.

## Implementation conventions

- Kotlin, Compose Material for Wear OS, native Android, Gradle Kotlin DSL, coroutines, StateFlow, kotlinx.serialization.
- Separate pure domain/protocol from platform adapters. Shared app ID and signing, separate namespaces and APKs.
- No generic accessibility controller, root, ADB at runtime, private DJI protocol, secure-lock bypass or disabling security controls.
- No arbitrary remote actions; allowlist configuration commands, authorize peer, validate session and revision, dedup, recheck guards, verify actual UI and report uncertainty.
- Keep changes small, tests first where useful, do not commit secrets, proprietary DJI APK or raw UI logs.
- Do not add dependencies without reason. Update documentation and architecture decisions with any justified deviations.
- Prefer no cloud service; test nearby Data Layer transport with internet disabled and Neo 2 Wi-Fi connected.
- Use epic branch / issue PR workflow in roadmap; obey repository branch protections. Do not merge incomplete or untested hardware work.
- Never claim physical tests ran unless they actually ran. Mark unavailable hardware cases BLOCKED and provide precise owner steps. Continue independent mock/CI tasks while blocked.

## First execution request

Start with E0, E1 and E2. Generate working scaffolding, mock implementation and automated tests. Use docs/build-and-test.md to verify. Then implement only the diagnostic portion of E3 and produce a hardware test checklist for the owner. Report changed files, executed tests, pending hardware evidence, limitations, and next actions. Do not claim the DJI adapter is working until evidence exists.

## Acceptance criteria

Two buildable APKs, correctly signed for communication; usable Samsung round watch UI; explicit authorization and session; mock Follow configuration with verified simulated result; all failure states clear; deterministic safety policy tested; no real DJI mutation enabled by default. Follow configuration on real Neo 2 is a separate gated milestone. The phone must remain unlocked and DJI Fly foreground for initial real configuration; secure locked-screen operation is research only.
