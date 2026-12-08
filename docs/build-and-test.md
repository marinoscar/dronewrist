# Build, install and test

## Toolchain

Use Android Studio stable, SDK platform/build tools matching the pinned AGP release, JDK version required by that AGP (choose and document; commonly JDK 17), Gradle wrapper, Kotlin and version catalog. Select compatible stable Compose for Wear OS, lifecycle, serialization and Google Play services wearable dependencies. Record exact versions in README after scaffolding. No dependencies on proprietary DJI binaries in the repository.

Proposed builds once scaffold exists (these commands are not available in the documentation-only repository yet):

```sh
./gradlew :core-protocol:test :core-domain:test
./gradlew :app-phone:assembleDebug :app-wear:assembleDebug
./gradlew :app-phone:lintDebug :app-wear:lintDebug
./gradlew check
```

Use a dedicated shared development signing key or the same local debug keystore for both APKs. For release configure one securely stored key for both app modules; build on same pipeline, verify certificate SHA-256 and identical applicationId using apksigner/aapt. No keys in source control. Build flavor differences must not break pairing; mock and real paths explicitly labeled and gated. Use separate APK artifacts with version, platform, checksum and signing information.

## Galaxy Watch deployment first

Modern Samsung watches use Wear OS powered by Samsung. Pair via Galaxy Wearable first. Enable developer options by tapping Software version in About watch > Software information, enable ADB debugging and wireless debugging. Exact names vary by One UI Watch version. Use Android Studio device pairing or ADB Wi-Fi pairing; phone and development workstation may use USB for phone.

```sh
adb devices -l
adb -s PHONE_SERIAL install -r app-phone/build/outputs/apk/debug/app-phone-debug.apk
adb pair WATCH_IP:PAIRING_PORT
adb connect WATCH_IP:DEBUG_PORT
adb devices -l
adb -s WATCH_SERIAL install -r app-wear/build/outputs/apk/debug/app-wear-debug.apk
```

Use actual displayed addresses/ports; pairing code is entered locally. Older OS versions may expose different wireless debugging flow. Disable debugging after installation. [Samsung guide](https://developer.samsung.com/sdp/blog/en/2024/04/30/connect-galaxy-watch-to-android-studio-over-wi-fi). No Play Store release needed. Install DJI Fly from official DJI download independently. Enable DroneWrist accessibility voluntarily, run mock smoke test and authorize watch; then follow hardware discovery. Never use release APKs from untrusted sources.

## CI

GitHub Actions on pull requests and main: validate Gradle wrapper, set up pinned JDK and Android SDK, cache Gradle, compile both modules, run pure and Android JVM tests, lint, upload debug APKs and reports. Build job must not use real drone, real permissions or device secrets. Add emulator-based instrumentation in a separate job where reliable. Validate Mermaid syntax via a pinned Mermaid CLI or equivalent; GitHub rendering is intended. Do not claim emulator validation equals hardware validation. Release workflow optional after owner approval and license selection; signed artifacts, checksum and compatibility matrix.

## Test matrix

| ID | Scenario | Expected |
|---|---|---|
| T01 | Phone/watch same app ID and signing | Capability discovery and handshake |
| T02 | Wrong certificate or missing phone app | Clear not-installed/disconnected |
| T03 | Mock Follow configuration | Verified SIMULATED result, no DJI action |
| T04 | Unsupported mode or unknown setting | Reject before adapter execution |
| T05 | Duplicate command / mismatched revision | At most one mutation; conflict/stale rejected |
| T06 | Delayed, malformed or oversized payload | Reject, no side effects |
| T07 | Link disappears before or during execution | Block, unknown if effect may have occurred |
| T08 | Phone locks / screen off / DJI background | Block; require user rearm |
| T09 | Permission revoked or process killed | End session; no replay |
| T10 | DJI unknown version, ambiguous selector or unexpected modal | No action |
| T11 | Readback fails after one of two settings | PARTIAL or UNKNOWN, no retries |
| T12 | Unauthorized peer attempts action | Reject |
| T13 | Round UI, large text, rotary input | Readable controls; no clipped actions |
| T14 | Fold7 folded/unfolded | Validated profile or blocked |
| T15 | Phone attached to DJI Wi-Fi, internet off | Nearby transport works or documented no-go |
| T16 | Real stationary Follow mode configuration | Positive grounded evidence and exact readback; otherwise no-go |
| T17 | Real Cycling Follow and other candidates | Individually validated or not exposed |
| T18 | Session expiry, process restart, watch resume | No stale ready status |
| T19 | Unknown/not-grounded aircraft state | Zero real adapter mutations |
| T20 | Phone and watch disagree on status | Stale/unknown; fresh observation required |

Target at least 100 mock command cycles with zero duplicate effects and 20 consecutive stationary verified cycles per supported real command/profile, with no unintended action. This is a proposed engineering threshold, not a certification. Measure end-to-end p50/p95 latency, reconnect behavior and timeout rates; record actual results, do not invent them. Test physical Samsung watch, Fold7 and Neo 2 separately from emulator; record OS/build/firmware and all failures.

## Release checklist

- CI green, both APKs install and share ID/certificate.
- Hardware compatibility report signed off by owner; exact supported subset disclosed.
- Permission and privacy review, no unexpected app actions.
- Mock mode explicit; unvalidated real mode disabled by default.
- Install, uninstall and revoke instructions verified.
- License selected by owner; no third-party APK bundled.
- Publish only tested functionality; locked-screen limitation in release notes.
