# Watch–phone protocol v1

## Transport and wire contract

Use MessageClient with UTF-8 JSON (kotlinx.serialization), bounded to 8 KiB per payload, max 1 outstanding mutation per session. Transport success is not execution success. Paths are exact:

| Path | Direction | Payload |
|---|---|---|
| /dronewrist/v1/hello | watch → phone | supported versions, nonce |
| /dronewrist/v1/hello-ack | phone → watch | negotiated version, authorization status |
| /dronewrist/v1/status-request | watch → phone | requestId, sessionId if active |
| /dronewrist/v1/status | phone → watch | snapshot, readiness, revision, capabilities |
| /dronewrist/v1/command | watch → phone | command envelope |
| /dronewrist/v1/ack | phone → watch | accepted/rejected |
| /dronewrist/v1/result | phone → watch | terminal outcome |
| /dronewrist/v1/end-session | either | sessionId |

Pairing handshake requires explicit phone confirmation of peer node with matching random short code; no commands until authorized. Design authorization message paths as part of P01 and document before implementation. Do not trust caller-supplied node identity; use MessageEvent.sourceNodeId. Keep authorization local; revoke/reset in phone UI.

## Command envelope

```json
{
  "version": 1,
  "requestId": "2e13f29a-e2c3-45cf-9e27-62f41520e99a",
  "sessionId": "session-random-opaque",
  "expectedRevision": 12,
  "issuedAtEpochMs": 1800000000000,
  "ttlMs": 5000,
  "command": {
    "type": "CONFIGURE_MODE",
    "mode": "FOLLOW",
    "settings": {}
  }
}
```

Timestamp is illustrative. Modes are stable domain enum names, not actual UI text. v1 allowlisted commands: CONFIGURE_MODE (stationary only), status request, end session. No arbitrary selectors. Settings map keys and values must match a capability snapshot published by the active adapter; use typed enums or validated numeric domains with units. For example distance values are provided by the verified adapter rather than hardcoded. Reject unknown keys and command types. Multi-setting execution may partially apply; report observed state, never claim atomicity.

## Status and result

```json
{
  "version": 1,
  "requestId": "2e13f29a-e2c3-45cf-9e27-62f41520e99a",
  "sessionId": "session-random-opaque",
  "outcome": "APPLIED_UI",
  "revision": 13,
  "evidence": "UI_OBSERVED",
  "observed": {"mode": "FOLLOW", "settings": {}},
  "reason": null
}
```

Status contains session ID, revision, readiness enum and reasons, observation age, adapter kind, model if known, capability list (mode ID, label, settings with allowed values, mutability), known state (including aircraft grounded state or unknown), and DJI build fingerprint. UI evidence must not be labeled as aircraft-confirmed. Mock evidence always labeled SIMULATED. Battery optional and nullable; no fake numbers.

Outcomes: APPLIED_UI, NO_CHANGE_VERIFIED, REJECTED, FAILED, PARTIAL, UNKNOWN. ACK ACCEPTED only after ingress validation and reservation, not confirmation. Result revision changes on newly observed state or readiness changes. Compare expectedRevision before executing.

## Timing and deduplication

Proposed tuning defaults: max command age 5s, status freshness 3s while watch active, ACK deadline 2s, end-to-end UI action deadline 10s. Validate measured latencies before changing. Use wall clock only for transmitted issuance with bounded clock skew check (handshake estimates offset; reject if uncertain); enforce local monotonic deadlines after receipt. No mutation retry on timeout, no queue after disconnect. Each session is random, short-lived, explicitly activated, invalidated on restart/lock/link loss, with a proposed 10-minute idle expiry. Watch must refresh on resume.

Reserve requestId before any UI effect. Dedup by authorized node + session + requestId; cached result returned for an identical duplicate only, conflicting payload rejected. Use in-memory bounded journal per active session and invalidate on process death; do not replay across sessions. Keep enough history for full session; if journal limit reached, close session. Unknown results require fresh observation and new explicit confirmation.

```mermaid
stateDiagram-v2
  [*] --> Received
  Received --> Rejected: Auth / age / revision / readiness failure
  Received --> Accepted: Valid and reserved
  Accepted --> Executing: Recheck guards
  Accepted --> Rejected: Guard changed
  Executing --> AppliedUI: Read-back matches
  Executing --> Partial: Some settings observed
  Executing --> Unknown: Timeout or lost state
  Executing --> Failed: Verified failure
  AppliedUI --> [*]
  Partial --> [*]
  Unknown --> [*]
  Failed --> [*]
  Rejected --> [*]
```

## Error codes

UNAUTHORIZED_NODE, PROTOCOL_MISMATCH, SESSION_EXPIRED, STALE_COMMAND, CLOCK_UNCERTAIN, STALE_REVISION, DUPLICATE_CONFLICT, BUSY, PHONE_LOCKED, SCREEN_OFF, ACCESSIBILITY_DISABLED, DJI_NOT_FOREGROUND, DJI_UNSUPPORTED_BUILD, DJI_NOT_CONNECTED, AIRCRAFT_STATE_UNKNOWN, AIRCRAFT_NOT_GROUNDED, UNSUPPORTED_MODE, INVALID_SETTING, SELECTOR_AMBIGUOUS, STATE_CHANGED, VERIFICATION_TIMEOUT, TRANSPORT_LOST, INTERNAL_ERROR. Do not expose raw exceptions to watch.

## Tests

Schema golden fixtures for both APKs, unknown/malformed/oversize messages, replay and dedup, session rotation, concurrency, delayed result, duplicate conflicting body, clock skew, revision mismatch, disconnect, partial result. A mock adapter must prove that invalid commands never call execute.
