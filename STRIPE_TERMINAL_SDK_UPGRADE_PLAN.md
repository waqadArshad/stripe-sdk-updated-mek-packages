# Stripe Terminal SDK upgrade plan — `mek_stripe_terminal`

**Strategy:** Option B — full upgrade to latest Stripe Terminal SDK  
**Document version:** 1.0  
**Last updated:** 2026-05-29  

---

## Executive summary

| Item | From | To |
|------|------|-----|
| Flutter package (`mek_stripe_terminal`) | **4.6.3** | **5.5.1** (semver major) |
| Android (`stripeterminal-taptopay` + `stripeterminal-core`) | **4.6.0** | **5.5.1** |
| iOS (`StripeTerminal`) | **4.6.0** | **5.5.1** |

This upgrade spans **~0.9 major native SDK versions** (4.6 → 4.7 → 5.0 → 5.5.1). The **5.0.0** release is a breaking migration; everything in 4.7.x and 5.1–5.5.x builds on top of that.

**Primary references**

- [mek_stripe_terminal on pub.dev](https://pub.dev/packages/mek_stripe_terminal) (current upstream: 4.6.3)
- [BreX900/mek-packages](https://github.com/BreX900/mek-packages) (upstream monorepo; this repo is your fork)
- [stripe/stripe-terminal-android](https://github.com/stripe/stripe-terminal-android) — [CHANGELOG](https://github.com/stripe/stripe-terminal-android/blob/master/CHANGELOG.md)
- [stripe/stripe-terminal-ios](https://github.com/stripe/stripe-terminal-ios) — [CHANGELOG](https://github.com/stripe/stripe-terminal-ios/blob/master/CHANGELOG.md)
- [Stripe Terminal Android 5.x migration guide](https://docs.stripe.com/terminal/references/sdk-migration-guide?terminal-sdk-platform=android)
- [Stripe Terminal iOS 5.x migration guide](https://docs.stripe.com/terminal/references/sdk-migration-guide?terminal-sdk-platform=ios)

---

## Table of contents

1. [Current baseline](#1-current-baseline)
2. [Target state](#2-target-state)
3. [Official SDK changes (4.6.0 → 5.5.1)](#3-official-sdk-changes-460--551)
4. [Community work to port](#4-community-work-to-port)
5. [Fork implementation phases](#5-fork-implementation-phases)
6. [POS app integration checklist](#6-pos-app-integration-checklist)
7. [Test matrix](#7-test-matrix)
8. [Release & distribution](#8-release--distribution)
9. [Risks & mitigations](#9-risks--mitigations)
10. [Master checklist (track progress)](#10-master-checklist-track-progress)
11. [Open decisions (POS-specific)](#11-open-decisions-pos-specific)

---

## 1. Current baseline

### 1.1 Versions in this fork

| Layer | Version | File |
|-------|---------|------|
| Dart package | `4.6.3` | `stripe_terminal/pubspec.yaml` |
| Android | `stripeterminal-taptopay:4.6.0`, `stripeterminal-core:4.6.0` | `stripe_terminal/android/build.gradle` |
| iOS | `StripeTerminal ~> 4.6.0` | `stripe_terminal/ios/mek_stripe_terminal.podspec` |

### 1.2 Architecture (how the plugin is built)

```
lib/src/platform/terminal_platform.dart   ← API contract (Dart)
        │
        ├─ dart run tool/generate_api.dart  (one_for_all)
        │     → lib/src/platform/terminal_platform.api.dart
        │     → android/.../api/TerminalApi.kt
        │     → ios/Classes/Api/TerminalApi.swift
        │
        ├─ android/.../TerminalPlugin.kt + mappings/*.kt
        └─ ios/Classes/TerminalPlugin.swift + mappings/*.swift
```

- Code generation: `one_for_all` / `one_for_all_generator` (monorepo paths in `pubspec.yaml`).
- Formatting: Android `./gradlew spotlessApply` (see package README).
- Package explicitly states **offline mode is not supported** in Dart; native 5.x supports offline — enabling it is a separate product decision.

### 1.3 Known 4.6.x API surface (Dart) — will change in 5.x

| Area | Current API (examples) |
|------|-------------------------|
| Init | `StripeTerminal.initTerminal(fetchToken: ...)` |
| Discovery | `Terminal.instance.discoverReaders(...)` |
| Connect | `connectReader(reader, *ConnectionConfiguration)` |
| Payment | `collectPaymentMethod` + `confirmPaymentIntent` |
| Handoff | `HandoffConnectionConfiguration`, `HandoffDiscoveryConfiguration`, `HandoffReaderDelegate` |
| Credentials | `clearCachedCredentials()` (no result type) |
| Tap to Pay UX | `TapToPayUxConfiguration` / `TapZone` |

---

## 2. Target state

### 2.1 Version targets

```gradle
// stripe_terminal/android/build.gradle
implementation "com.stripe:stripeterminal-taptopay:5.5.1"
implementation "com.stripe:stripeterminal-core:5.5.1"
```

```ruby
# stripe_terminal/ios/mek_stripe_terminal.podspec
s.dependency 'StripeTerminal', '~> 5.5.1'
```

```yaml
# stripe_terminal/pubspec.yaml
version: 5.5.1
```

### 2.2 Platform requirements after upgrade

| Platform | Requirement | Notes |
|----------|-------------|--------|
| Android (Terminal general) | `minSdk` 26+ | Unchanged for core SDK |
| Android (Tap to Pay) | **API 33+ (Android 13)** | Required for TTPA on 5.x |
| Android (Tap to Pay) | Hardware-backed KeyStore | `FEATURE_HARDWARE_KEYSTORE` ≥ 100 |
| Android (Tap to Pay) | Security patch within **12 months** (5.2+) | Connection may fail otherwise |
| iOS | **15.0+** deployment target | Per community 5.1.1 PR |
| Flutter | `sdk: '>=3.5.0 <4.0.0'`, `flutter: '>=3.24.0'` | Re-verify against 5.x SDK docs |

### 2.3 New Dart capabilities to expose (minimum for parity + fixes)

- [ ] `Terminal.init` wrapper (keep `initTerminal` as deprecated alias optional)
- [ ] `processPaymentIntent`, `processSetupIntent`, `processRefund`
- [ ] `easyConnect`
- [ ] Renamed configuration types (see §3.2)
- [ ] `ConnectionStatus.reconnecting`
- [ ] `ClearCachedCredentialsResult` on `clearCachedCredentials`
- [ ] Apps on Devices (rename from Handoff)
- [ ] iOS: `isAppleAccountLinked` (from [PR #148](https://github.com/BreX900/mek-packages/pull/148))
- [ ] Cherry-pick: nullable `ReceiptDetails.authorizationResponseCode` ([PR #147](https://github.com/BreX900/mek-packages/pull/147))

---

## 3. Official SDK changes (4.6.0 → 5.5.1)

### 3.1 Incremental: 4.6.0 → 4.7.6

| Version | Date | Highlights |
|---------|------|------------|
| **4.7.0** | 2025-09-05 | New disconnect reasons; offline payment forwarding when connection token expires |
| **4.7.1** | 2025-09-10 | **16 KB page alignment** (newer Android devices) |
| **4.7.2** | 2025-09-23 | **ANR during Terminal init** on some devices |
| **4.7.3** | 2025-09-25 | Interac (Canada) TTPA preview; Tap to Pay KEY_ERROR / compatibility fixes |
| **4.7.4** | 2025-10-29 | `kotlinx.datetime` 0.7.0+ compatibility |
| **4.7.5** | 2025-11-04 | Duplicate class fix (`kotlinx.datetime`) |
| **4.7.6** | 2025-12-03 | Tap & Chip USB truncated device info / firmware update issue |

### 3.2 Major: 5.0.0 (breaking — required migration)

Source: [Android 5.0.0 changelog](https://github.com/stripe/stripe-terminal-android/blob/master/CHANGELOG.md), [migration guide](https://docs.stripe.com/terminal/references/sdk-migration-guide?terminal-sdk-platform=android).

#### New features

| Feature | Description |
|---------|-------------|
| `processPaymentIntent` / `processSetupIntent` / `processRefund` | Single call: collect + confirm |
| `easyConnect` | Discover + connect in one step (TTPA, smart readers, Apps on Devices) |
| `stripeterminal-ktx` | Optional Kotlin coroutines module (not required for Flutter plugin) |
| `RECONNECTING` | New `ConnectionStatus` during auto-reconnect |
| Collect data preview | `CollectData.Magstripe`, `CollectData.NfcUid` (beta) |

#### Breaking API renames (native → map to Dart)

| 4.x | 5.x |
|-----|-----|
| `Terminal.initTerminal(...)` | `Terminal.init(..., offlineListener)` |
| `CollectConfiguration` | `CollectPaymentIntentConfiguration` |
| `ConfirmConfiguration` | `ConfirmPaymentIntentConfiguration` |
| `SetupIntentConfiguration` | `CollectSetupIntentConfiguration` |
| `RefundConfiguration` | `CollectRefundConfiguration` |
| `Handoff*` | `AppsOnDevices*` |
| `Reader.serial` / `rawSerialNumber` | `Reader.serialNumber` only |
| `collectRefundPaymentMethod` + `confirmRefund` | Deprecated → `processRefund` |

#### Breaking behavior

- `Terminal.connectedReader` is **null until connect fully completes** (was set earlier during in-progress connect).
- **Customer cancellation enabled by default** on smart readers during collect flows (disable via collect config).
- `clearCachedCredentials` requires **no connected reader**; returns `ClearCachedCredentialsResult`; fails with `UNEXPECTED_OPERATION` if connected.
- **Tap to Pay Android:** min OS **API 33**; hardware KeyStore checks; production fails with `TAP_TO_PAY_INSECURE_ENVIRONMENT` if dev options / USB debugging enabled (simulated reader exempt).
- `TapToPayUxConfiguration.TapZone` refactored (`TapZone.Left`, `Right`, `Above`, `Below` with bias).
- Stripe Reader **P400** support removed.

### 3.3 Releases 5.1.0 → 5.5.1

| Version | Date | Highlights |
|---------|------|------------|
| **5.1.0** | 2025-12-03 | Simulated MOTO; QR on mobile readers |
| **5.1.1** | 2025-12-16 | TLS root certificate updates for Stripe domains |
| **5.2.0** | 2026-01-30 | TTPA: 12-month security patch requirement; PIN UI redesign; **discoverReaders while connected** fix; layout conflict fix with Stripe Payments SDK |
| **5.3.0** | 2026-03-03 | Fix: discover while connected → "no API key" errors |
| **5.4.0** | 2026-03-30 | TTPA memory / insecure-environment fixes; faster offline fallback; auto-reconnect hang fix |
| **5.4.1** | 2026-04-13 | TTPA connection memory allocation fix |
| **5.5.0** | 2026-05-06 | Surcharge API refactor (**breaking** if using surcharge preview); simulated reader update API; TTPA simulated UX customization |
| **5.5.1** | 2026-05-22 | **Fix:** TTPA transactions above regional PIN limit (regression from 5.4.0) |

### 3.4 ROADMAP.md backlog (not in 4.6.3 — decide per feature)

| Item | Action for this upgrade |
|------|-------------------------|
| Permissions at `discoverReaders` not `init` | Implement + document in README |
| `Reader.device` → `bluetoothDevice` / `usbDevice` (Android) | Map in `ReaderMappings` if POS uses device info |
| Nullable `PaymentIntent.id` (offline) | Only if enabling offline |
| `collectInputs`, reader settings APIs | Optional; track as follow-up |

---

## 4. Community work to port

None of these are merged into upstream `main`; use as **reference implementations**.

| PR | Target SDK | Scope | Use for |
|----|------------|-------|---------|
| [#148](https://github.com/BreX900/mek-packages/pull/148) | **5.5.0** | Android + iOS, `isAppleAccountLinked` | Latest dependency versions + iOS TTP |
| [#143](https://github.com/BreX900/mek-packages/pull/143) | **5.1.1** | Android-focused (~38 files) | **Primary 5.0 migration blueprint**: `easyConnect`, `processPaymentIntent`, config renames, `reconnecting`, iOS 15 |
| [#147](https://github.com/BreX900/mek-packages/pull/147) | 4.6.x | Nullable `authorizationResponseCode` | **Apply immediately** — production TTPA crash |
| [#128](https://github.com/BreX900/mek-packages/pull/128) | 4.6.x | `interacPresent` iOS typo | Apply if Canada Interac |
| [#138](https://github.com/BreX900/mek-packages/pull/138) | — | Model alignment | Review diff before merge |
| [#146](https://github.com/BreX900/mek-packages/pull/146) | 4.7.3 | Minimal bump | Not needed if jumping straight to 5.5.1 |

**Suggested port order:** #147 → #143 (5.x core) → #148 (5.5.x + iOS) → #128 / #138 as applicable.

---

## 5. Fork implementation phases

### Phase 0 — Prep & branch

- [ ] Create branch: `feat/stripe-terminal-5.5.1`
- [ ] Document POS app usage of Terminal APIs (grep for `mek_stripe_terminal`, `Handoff`, `collectPaymentMethod`, etc.)
- [ ] Confirm POS hardware meets **Android 13+** for Tap to Pay (if used)
- [ ] Align stakeholders on **semver 5.5.1** breaking Dart API

### Phase 1 — Quick wins (no SDK bump yet)

- [ ] Port [PR #147](https://github.com/BreX900/mek-packages/pull/147): `ReceiptDetails.authorizationResponseCode` → `String?`
  - [ ] `lib/src/models/card.dart`
  - [ ] `dart run tool/generate_api.dart`
  - [ ] `dart run build_runner build --delete-conflicting-outputs`
- [ ] Port [PR #128](https://github.com/BreX900/mek-packages/pull/128) if using Interac on iOS
- [ ] Review [PR #138](https://github.com/BreX900/mek-packages/pull/138) for additional nullable / enum fixes

### Phase 2 — Native dependency bump

- [ ] `stripe_terminal/android/build.gradle` → `5.5.1` for `stripeterminal-taptopay` and `stripeterminal-core`
- [ ] `stripe_terminal/ios/mek_stripe_terminal.podspec` → `StripeTerminal ~> 5.5.1`
- [ ] iOS: set **platform :ios, '15.0'** (or higher) in podspec / example Podfile
- [ ] `stripe_terminal/pubspec.yaml` → `version: 5.5.1`
- [ ] `stripe_terminal/README.md` → SDK version lines + link to Stripe migration guide
- [ ] `stripe_terminal/CHANGELOG.md` → new `## 5.5.1` section with breaking changes
- [ ] Re-verify BouncyCastle / `packagingOptions` in README still apply ([issue #349](https://github.com/stripe/stripe-terminal-android/issues/349))

### Phase 3 — Kotlin (`TerminalPlugin.kt` + mappings)

Reference: [PR #143 file list](https://github.com/BreX900/mek-packages/pull/143/files), [PR #148](https://github.com/BreX900/mek-packages/pull/148/files).

#### 3.1 Initialization & lifecycle

- [ ] Replace `Terminal.initTerminal(...)` with `Terminal.init(..., offlineListener = null)` (or expose `OfflineListener` later)
- [ ] Keep `TerminalApplicationDelegate.onCreate` in `onAttachedToActivity`
- [ ] Update `onClearCachedCredentials` to use new result type and enforce disconnect semantics

#### 3.2 Configuration & discovery mappings

- [ ] `ConnectionCofiguration.kt` — Apps on Devices rename, parameter order changes for Internet config
- [ ] `ReaderMappings.kt` — `serialNumber` only; new device types / disconnect reasons
- [ ] `DisconnectReasonMappings.kt` — `bluetoothPeerRemovedPairingInformation`, etc.
- [ ] **New:** `EasyConnectConfigurationMappings.kt` (from PR #143)
- [ ] `DiscoveryConfiguration` — `discoveryFilter` for internet readers
- [ ] `TapToPayUXConfigurationMappings.kt` — new `TapZone` model

#### 3.3 Payment flows

- [ ] `CollectConfiguration` → `CollectPaymentIntentConfiguration` in all builder usages
- [ ] `ConfirmConfiguration` → `ConfirmPaymentIntentConfiguration`
- [ ] `SetupIntentConfiguration` → `CollectSetupIntentConfiguration`
- [ ] `RefundConfiguration` → `CollectRefundConfiguration`
- [ ] Implement native bridges for:
  - [ ] `processPaymentIntent`
  - [ ] `processSetupIntent`
  - [ ] `processRefund`
  - [ ] `easyConnect`
- [ ] Default `customerCancellation` behavior documented in Dart doc comments

#### 3.4 Other

- [ ] `PaymentIntentMappings.kt` — surcharge / amountDetails changes if exposed
- [ ] `ExceptionMappings.kt` — new error codes (`TAP_TO_PAY_INSECURE_ENVIRONMENT`, etc.)
- [ ] `ReaderDelegatePlugin.kt` — reconnect / `RECONNECTING` handling
- [ ] Run `./gradlew spotlessApply` under `stripe_terminal/android`

### Phase 4 — Swift (`TerminalPlugin.swift` + mappings)

- [ ] Mirror all Kotlin mapping changes (PR #148 is the best reference for iOS 5.5)
- [ ] `Terminal.init` vs `initTerminal` (SCP naming on iOS)
- [ ] Apps on Devices rename from Handoff
- [ ] Add `isAppleAccountLinked` API if exposing Tap to Pay on iPhone helpers
- [ ] Verify example iOS project builds on Xcode 16+ (4.6.3 fixed pre-16.3 comma issue)

### Phase 5 — Dart public API

#### 5.1 New / renamed models

- [ ] `lib/src/models/easy_connect_configuration.dart` (new)
- [ ] `lib/src/models/discovery_filter.dart` (new)
- [ ] `lib/src/models/clear_cached_credentials_result.dart` (new)
- [ ] `connection_configuration.dart` — `AppsOnDevices*` types; deprecate or remove `Handoff*`
- [ ] `discovery_configuration.dart` — filter support
- [ ] `disconnect_reason.dart` — new enum values
- [ ] `payment_intent.dart` — surcharge field moves (5.5.0 breaking if using surcharge preview)
- [ ] `tap_to_pay_ux_configuration.dart` — `TapZone` refactor
- [ ] `reader.dart` — connection status includes `reconnecting`
- [ ] `terminal_exception.dart` — align error codes with 5.x

#### 5.2 `terminal_platform.dart` contract

- [ ] Add platform methods: `easyConnect`, `processPaymentIntent`, `processSetupIntent`, `processRefund`
- [ ] Update `init` signature if exposing `OfflineListener`
- [ ] Update `clearCachedCredentials` return type
- [ ] Rename parameters on collect/confirm/setup/refund to match 5.x config class names

#### 5.3 `terminal.dart` facade

- [ ] Expose new methods on `Terminal` class
- [ ] Optional: keep `collectPaymentMethod` + `confirmPaymentIntent` as thin wrappers
- [ ] Update `clearCachedCredentials` docs (must disconnect first)
- [ ] Add `@Deprecated` for Handoff types → AppsOnDevices aliases (one release) if needed for POS migration

#### 5.4 Code generation

```bash
cd stripe_terminal
dart run tool/generate_api.dart
dart run build_runner build --delete-conflicting-outputs
dart run index_generator   # if library exports changed
```

- [ ] Verify `terminal_platform.api.dart`, `TerminalApi.kt`, `TerminalApi.swift` compile
- [ ] Export new public types from `lib/mek_stripe_terminal.dart`

### Phase 6 — Example app

- [ ] `example/lib/screens/payments_screen.dart` — demonstrate `processPaymentIntent` (per PR #143)
- [ ] `example/lib/screens/readers_screen.dart` — `easyConnect` path for Tap to Pay
- [ ] `example/lib/utils/reader_delegates.dart` — Apps on Devices delegate rename
- [ ] `example/lib/utils/permission_utils.dart` — request permissions before **discover**, not only init
- [ ] `example/android` — `minSdk` / `compileSdk` / AGP compatibility with 5.5.1
- [ ] `example/ios` — deployment target 15.0+

### Phase 7 — Documentation & ROADMAP

- [ ] Update `README.md`: SDK 5.5.1, Android 13 for TTPA, iOS 15+, migration link
- [ ] Update `ROADMAP.md`: mark completed items; leave offline/collectInputs as backlog unless scoped
- [ ] Add **MIGRATION.md** (optional): 4.6 → 5.5 Dart API mapping for POS team

---

## 6. POS app integration checklist

Apply after fork tag `v5.5.1` (or git ref) is available.

### 6.1 Dependency

- [ ] Replace `mek_stripe_terminal: ^4.6.3` with fork reference, e.g.:

```yaml
dependencies:
  mek_stripe_terminal:
    git:
      url: <your-fork-url>
      ref: v5.5.1
      path: stripe_terminal
```

- [ ] Run `flutter pub get` and resolve any `one_for_all` / monorepo path overrides if vendoring whole repo

### 6.2 Android app (`android/app`)

- [ ] `compileSdk` ≥ 35 (plugin uses 35)
- [ ] Confirm **minSdk**: 26 general; **33+** if Tap to Pay on Android is required on 5.x
- [ ] `Application` subclass calling `TerminalApplicationDelegate.onCreate` (required)
- [ ] Permissions: `ACCESS_FINE_LOCATION`; Bluetooth scan/connect (API 31+); `HIDE_OVERLAY_WINDOW` for TTPA (4.2+)
- [ ] BouncyCastle exclusions / `packagingOptions` from plugin README if duplicate class errors
- [ ] Production builds: no USB debugging / dev options on TTPA devices (or handle `TAP_TO_PAY_INSECURE_ENVIRONMENT`)
- [ ] 16 KB page size devices: validated on 5.5.1 (fixed in 4.7.1+)

### 6.3 iOS app

- [ ] Deployment target **15.0+**
- [ ] `Info.plist`: location, Bluetooth, background `bluetooth-central`
- [ ] Tap to Pay on iPhone entitlement: `com.apple.developer.proximity-reader.payment.acceptance`
- [ ] Use `isAppleAccountLinked` if flow depends on Apple account state (new in 5.5 PR)

### 6.4 Dart / business logic

- [ ] **Init:** `StripeTerminal.initTerminal` — confirm wrapper still works; no code change if alias kept
- [ ] **Permissions:** request before `discoverReaders`, not only at app start
- [ ] **Handoff → Apps on Devices:** rename types if used
- [ ] **Payment flow:** choose one:
  - [ ] Keep `collectPaymentMethod` + `confirmPaymentIntent`, or
  - [ ] Migrate to `processPaymentIntent` (recommended for new code)
- [ ] **Connect flow:** consider `easyConnect` for Tap to Pay / smart readers
- [ ] **Credentials:** always `disconnectReader` before `clearCachedCredentials`
- [ ] **UI:** handle `ConnectionStatus.reconnecting`; do not rely on `connectedReader` during connect
- [ ] **Customer cancel:** expect default enabled on smart readers; pass disable flag if needed
- [ ] **Tap zone UX:** update `TapToPayUxConfiguration` if customized (5.0 `TapZone` breaking change)
- [ ] **Errors:** handle `TAP_TO_PAY_INSECURE_ENVIRONMENT`, nullable receipt fields (post-#147)
- [ ] **Surcharge:** if using preview, migrate to `amountDetails.surchargeDetails` (5.5.0 breaking)

### 6.5 Backend

- [ ] Connection token endpoint unchanged
- [ ] PaymentIntent / SetupIntent creation unchanged
- [ ] Capture still server-side after `processPaymentIntent` / `confirmPaymentIntent` success

---

## 7. Test matrix

### 7.1 Plugin example app

| # | Scenario | Android | iOS |
|---|----------|---------|-----|
| 1 | Cold start → init → discover → connect (simulated) | [ ] | [ ] |
| 2 | Tap to Pay connect (`easyConnect` or discover+connect) | [ ] | [ ] |
| 3 | Payment via `processPaymentIntent` | [ ] | [ ] |
| 4 | Payment via collect + confirm (legacy path) | [ ] | [ ] |
| 5 | Cancel during collect | [ ] | [ ] |
| 6 | Customer cancellation on smart reader | [ ] | [ ] |
| 7 | `disconnectReader` → `clearCachedCredentials` | [ ] | [ ] |
| 8 | Hot restart / reconnect / `RECONNECTING` | [ ] | [ ] |
| 9 | `setTapToPayUXConfiguration` | [ ] | [ ] |
| 10 | Setup intent flow | [ ] | [ ] |
| 11 | Refund via `processRefund` | [ ] | [ ] |

### 7.2 POS app (production hardware)

| # | Scenario | Pass |
|---|----------|------|
| 1 | Full sale: discover → connect → pay → capture on backend | [ ] |
| 2 | Declined card / retry | [ ] |
| 3 | Reader unexpected disconnect + recovery | [ ] |
| 4 | Switch test/live Stripe keys (`clearCachedCredentials`) | [ ] |
| 5 | TTPA on supported device (Android 13+, patch &lt; 12 months) | [ ] |
| 6 | TTPA amount above PIN limit (validates 5.5.1 fix) | [ ] |
| 7 | No crash on `confirmPaymentIntent` when `authorizationResponseCode` is null | [ ] |
| 8 | Long session (no `TooManyRequestsException` / connectivity leak) | [ ] |

### 7.3 Regression targets (bugs fixed in skipped versions)

| Bug area | Fixed in | Test |
|----------|----------|------|
| ANR on init | 4.7.2 | [ ] Cold start on affected OEM |
| 16 KB page alignment | 4.7.1 | [ ] Android 15+ device |
| discover while connected / API key | 5.3.0 | [ ] Re-discover without disconnect |
| TTPA memory / insecure env | 5.4.x | [ ] Connect on production-like device |
| PIN limit amount failure | 5.5.1 | [ ] High-amount TTPA + PIN |
| Post-success receipt null crash | PR #147 | [ ] Real TTPA transaction |

---

## 8. Release & distribution

### 8.1 Fork release checklist

- [ ] All Phase 5–6 checklists complete
- [ ] `CHANGELOG.md` entry for `5.5.1`
- [ ] Git tag: `stripe_terminal-v5.5.1` or `v5.5.1`
- [ ] POS team given migration notes (Handoff rename, TTPA OS requirements, optional `processPaymentIntent`)

### 8.2 Consumption options

| Method | When to use |
|--------|-------------|
| **Git dependency** | Recommended until (if) publishing private pub package |
| **Path dependency** | Local monorepo development |
| **pub.dev** | Only if you publish fork publicly |

### 8.3 Estimated effort (planning)

| Workstream | Estimate |
|------------|----------|
| Plugin: cherry-picks (#147, #128) | 0.5–1 day |
| Plugin: 5.0 migration (Android, port #143) | 5–8 days |
| Plugin: iOS 5.5 parity (port #148) | 3–5 days |
| Example + codegen + CI | 1–2 days |
| POS app integration + QA | 3–7 days |
| **Total** | **~2–4 weeks** (both platforms, full QA) |

---

## 9. Risks & mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| 5.0 API drift vs PR #143 (5.1.1) | Compile errors | Use #148 for 5.5.0 versions; diff against official 5.5.1 API docs |
| iOS untested in #143 | iOS broken in production | Require #148 iOS changes + device QA before POS iOS release |
| POS devices &lt; Android 13 | TTPA blocked | Audit device fleet; keep 4.6.x branch only if legacy devices must be supported |
| Breaking Dart API (Handoff rename) | POS compile failures | Deprecation aliases for one release; migration doc |
| Offline scope creep | Large extra effort | Explicitly out of scope unless §11 decides otherwise |
| Stripe + Flutter Stripe SDK layout conflict | Build failure | 5.2.0 changelog: verify no duplicate layout resources |

---

## 10. Master checklist (track progress)

Copy to issue tracker / project board.

### Milestone A — Foundation
- [ ] A1 Branch created
- [ ] A2 PR #147 merged in fork
- [ ] A3 PR #128 / #138 reviewed and applied if needed
- [ ] A4 Native deps 5.5.1 (Android + iOS)

### Milestone B — Plugin 5.x native
- [ ] B1 Android compiles (`./gradlew assemble`)
- [ ] B2 iOS compiles (example app)
- [ ] B3 `init` + credentials API updated
- [ ] B4 Config type renames in mappings
- [ ] B5 `processPaymentIntent` / `processSetupIntent` / `processRefund`
- [ ] B6 `easyConnect`
- [ ] B7 Apps on Devices rename complete
- [ ] B8 `isAppleAccountLinked` (iOS)
- [ ] B9 Codegen regenerated; Dart analyzer clean

### Milestone C — Plugin polish
- [ ] C1 Example app updated
- [ ] C2 README / CHANGELOG / optional MIGRATION.md
- [ ] C3 Example test matrix (§7.1) passed
- [ ] C4 Tag `v5.5.1` on fork

### Milestone D — POS integration
- [ ] D1 POS depends on fork `5.5.1`
- [ ] D2 Android / iOS project settings updated
- [ ] D3 Dart migration (Handoff, payment flow, permissions)
- [ ] D4 POS test matrix (§7.2) passed
- [ ] D5 Production rollout plan (staged % or internal pilot)

---

## 11. Open decisions (POS-specific)

Fill in before implementation starts:

| # | Question | Decision |
|---|----------|----------|
| 1 | Reader types in use (TTPA, Bluetooth, Internet, USB, simulated) | _TBD_ |
| 2 | iOS in scope for same release as Android? | _TBD_ |
| 3 | Migrate to `processPaymentIntent` or keep collect+confirm? | _TBD_ |
| 4 | Use `easyConnect` for TTPA? | _TBD_ |
| 5 | Enable offline mode in 5.x? | _TBD_ (default: **no**) |
| 6 | Minimum POS Android version / device list | _TBD_ |
| 7 | Surcharge preview in use? | _TBD_ |
| 8 | Git fork URL + tag naming convention | _TBD_ |

---

## Appendix A — Implementation flow

```mermaid
flowchart TD
  Start([Start Option B]) --> P147[Port PR 147 nullable receipt]
  P147 --> Bump[Bump native deps to 5.5.1]
  Bump --> Android[Android: port PR 143 + 148 mappings]
  Android --> iOS[iOS: port PR 148 mappings]
  iOS --> Dart[Dart API + one_for_all regenerate]
  Dart --> Example[Example app + plugin tests]
  Example --> Tag[Tag fork v5.5.1]
  Tag --> POS[POS integration checklist]
  POS --> QA[Production hardware QA]
  QA --> Done([Release])
```

---

## Appendix B — Key files in this fork

| Path | Purpose |
|------|---------|
| `stripe_terminal/pubspec.yaml` | Package version & constraints |
| `stripe_terminal/android/build.gradle` | Stripe Android artifact versions |
| `stripe_terminal/ios/mek_stripe_terminal.podspec` | Stripe iOS pod version |
| `stripe_terminal/lib/src/platform/terminal_platform.dart` | API contract for codegen |
| `stripe_terminal/lib/src/terminal.dart` | Public `Terminal` facade |
| `stripe_terminal/tool/generate_api.dart` | one_for_all entrypoint |
| `stripe_terminal/android/.../TerminalPlugin.kt` | Android bridge |
| `stripe_terminal/ios/Classes/TerminalPlugin.swift` | iOS bridge |
| `stripe_terminal/ROADMAP.md` | Upstream feature backlog |
| `stripe_terminal/CHANGELOG.md` | Package release notes |

---

## Appendix C — Version mapping summary

```
mek_stripe_terminal 4.6.3
├── Android stripeterminal-* 4.6.0
└── iOS StripeTerminal 4.6.0
         │
         │  (+ 4.7.0–4.7.6 fixes: ANR, 16KB, offline token, etc.)
         ▼
Stripe Terminal SDK 5.0.0  ← BREAKING MIGRATION
         │
         │  (+ 5.1–5.5 fixes: TTPA, reconnect, PIN limit, surcharge API, …)
         ▼
mek_stripe_terminal 5.5.1   ← TARGET
├── Android stripeterminal-* 5.5.1
└── iOS StripeTerminal 5.5.1
```

---

*End of upgrade plan.*
