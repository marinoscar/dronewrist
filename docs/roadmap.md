# Implementation roadmap and Claude Code backlog

Each phase is an epic with explicit dependencies and acceptance criteria. Implement the mock end-to-end vertical slice before touching live DJI. Hardware evidence is a human gate, not something a coding agent can infer. If an experiment fails, document results and leave real controls disabled.

| Epic | Deliverables | Depends on | Exit gate |
|---|---|---|---|
| E0 | Toolchain, modules, CI, design ADRs | None | Both APKs build; pure tests green |
| E1 | Protocol, domain policy, mock adapter | E0 | Golden fixtures and fail-closed tests |
| E2 | Samsung Watch UI + phone setup + pairing | E1 | Physical watch mock roundtrip |
| E3 | DJI accessibility discovery | E0, hardware owner | Evidence-backed compatibility go/no-go |
| E4 | First real Follow configuration | E1–E3 | Stationary readback tests and guard tests |
| E5 | Additional verified shooting modes | E4 | Per-mode compatibility records |
| E6 | Packaging, documentation, usability | E2/E4 | Signed APK pair and release checklist |
| E7 | Phone-in-pocket research | E3 | Evidence report, not a promise of implementation |

```mermaid
flowchart LR
  E0[E0 scaffold] --> E1[E1 domain and mock]
  E1 --> E2[E2 watch vertical slice]
  E0 --> E3[E3 hardware probe]
  E2 --> G{Hardware gate}
  E3 --> G
  G -->|Go| E4[E4 Follow configuration]
  G -->|No-go| M[Mock and read-only release]
  E4 --> E5[E5 other verified modes]
  E4 --> E6[E6 packaging]
  M --> E6
  E3 --> E7[E7 pocket research]
```

## Issue-level implementation tasks

### E0 — Foundation
- E0.1 Bootstrap Gradle Kotlin DSL, version catalog and wrapper; create proposed modules; document actual dependency versions.
- E0.2 Configure phone/watch manifests, shared applicationId and signing, watch-only feature and separate namespaces; build and install hello-world APKs.
- E0.3 CI workflow for lint, tests and both builds; artifact naming and checksum; add gitignore and local setup.
- E0.4 ADRs for transport, safety scope, no backend and profile compatibility; add Mermaid validation.

### E1 — Protocol and core
- E1.1 Implement strict serialization, path constants, bounded schemas and golden JSON fixtures.
- E1.2 Implement command validator, readiness policy, revisions, session expiry, clock abstraction, one-at-a-time coordinator and dedup journal. Tests T04–T12, T18–T19.
- E1.3 Implement adapter interfaces and deterministic mock; fault injection for disconnect, timeout, partial, unavailable.
- E1.4 Implement application state repositories and audit abstraction; no sensitive data.

### E2 — Samsung first vertical slice
- E2.1 Implement CapabilityClient discovery, nearby peer filtering and phone/watch listener integration.
- E2.2 Implement explicit pairing approval, session activation, revocation and status exchange.
- E2.3 Implement phone Compose setup UI and mock mode; permission rationale, session stop, diagnostics.
- E2.4 Implement round Wear OS UI, settings and review, pending/results, haptics, error mapping and accessibility semantics.
- E2.5 Run emulator tests and physical Samsung watch roundtrip T01–T03, T13, T15, T18, T20. Verify actual hardware; leave unrun cases marked pending.

### E3 — Real DJI feasibility
- E3.1 Build opt-in diagnostic AccessibilityService scoped to verified DJI package; local redacted observations.
- E3.2 Owner runs stationary probe and records exact device/firmware profile, UI selectors, grounded state evidence and readback.
- E3.3 Measure lock/foreground/posture behavior, offline nearby link. Produce compatibility report and go/no-go. No real mutations before documented gate.

### E4 — Follow
- E4.1 Implement compatibility registry, semantic selector resolver and bounded event-based waits using observed fixtures.
- E4.2 Implement Follow select and independently verified parameter recipes, per-step readiness checks and readback. Expose only verified capabilities.
- E4.3 Implement partial/unknown handling and immediate session block; test T07–T11, T14–T16, T19.
- E4.4 Owner stationary acceptance: 20 consecutive verified cycles per command, no unintended action. Record evidence before enabling profile.

### E5 — Other modes
- One issue per candidate mode: Cycling Follow first; then Spotlight, Circle, Dronie, Rocket and SelfieShot if requested and validated. Every recipe uses same gate, no assumed parameters or mode activation. No direct flight commands.

### E6 — Packaging
- E6.1 Verify APK pair certificates, IDs and installation on Galaxy Watch; publish instructions and limitations.
- E6.2 Complete privacy/security review, audit export/delete and owner test checklist.
- E6.3 Draft release only after license and signing decisions; no unverified compatibility claims.

### E7 — Pocket use research
- Investigate ordinary OS-supported behavior and official DJI integration options; document feasibility with secure device settings intact. No keyguard bypass, no undocumented protocol. If not feasible, retain attended setup as supported mode.

## Execution workflow

For each epic create an epic branch from main (e.g. epic/e2-samsung-watch). Create issue branches from the epic branch; one PR per issue targets the epic branch, tests and review before merge. When all issues and exit gates are complete, open final epic PR to main, enforce required checks and merge only after approval policy permits. Do not mark hardware-gated issues complete without physical evidence. Keep docs in sync; no unrelated refactors.

Definition of done: implementation, tests, lint, docs, meaningful error states, scope compliance, compatibility evidence when applicable, clean PR and no secrets. Any blocked real adapter work should not block mock UI and infrastructure development, but must block declaring real support.
