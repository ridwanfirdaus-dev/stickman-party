# Target compatibility: Stickman Party (com.PlayMax.playergames)

Status: **NOT PATCHABLE via Morphe DEX fingerprints** — verified by static analysis.
This document records verified facts, not assumptions. Last analyzed: 2026-12-16.

## Target identity (verified via `aapt dump badging` on the analyzed APK)

- Package: `com.PlayMax.playergames`
- Version name: `2.4.9.2`, version code: `88`
- minSdk 24, targetSdk 36
- Permissions include `com.android.vending.BILLING`
- APK provenance caveat: the analyzed APK was sourced outside Google Play
  (APKPure). It matches the public Play listing metadata but is **not** a
  Play-verified build. Re-verify against a Play-sourced APK before any future
  patch work.

## Architecture (verified by decoding the APK with apktool)

The game is a **Unity IL2CPP** title:

- `lib/arm64-v8a/libil2cpp.so` (63 MB) and `libunity.so` — all gameplay logic,
  including the coin economy, item unlocks, and save/state handling, lives in
  compiled native IL2CPP code, not in DEX.
- The app's own Java/Kotlin package `com.PlayMax.playergames` contains only
  three generated resource classes (`R`, `R$mipmap`, `R$string`). A grep for
  `coin`, `currency`, `unlock`, and `entitlement` across the entire app package
  returns **zero matches**.
- The manifest declares **no custom app activities or services** — only the
  stock `com.unity3d.player.UnityPlayerActivity` wrapper and library components.
- `assets/` contains Unity data files plus `global-metadata.dat`-backed IL2CPP
  metadata; none of it is DEX.

Morphe patches work by fingerprinting **DEX/smali** classes and methods. There
is no game-owned DEX code to fingerprint, so no game-specific Morphe patch is
technically possible for this title.

## Non-game DEX subsystems (mapped, none are safe or relevant patch targets)

| Package | What it is | Why not a target |
|---|---|---|
| `com.pairip` (+ `libpairipcore.so`) | Google Play Integrity / PairIP tamper protection: `SignatureCheck`, `licensecheck` (`LicenseClient`, `ResponseValidator`), `VMRunner` | Patching around it would bypass app integrity protection — prohibited. Any DEX modification also risks tripping its signature check. |
| `com.android.billingclient` | Stock Google Play Billing Library (incl. `ProxyBillingActivity`) | Off-limits: no purchase-verification or billing modification. |
| `com.unity3d.services.store.gpbl.bridges.billingclient` | Unity IAP bridge over Play Billing | Same as above. |
| `com.iab.omid` | IAB Open Measurement SDK (ad viewability, part of Unity Ads) | Not billing and not game logic; ad-fraud-adjacent, not a legitimate target. |
| `com.malyawka` | ANR watchdog / crash dialogs | Unrelated to gameplay economy. |
| `com.google.*`, `gatewayprotocol`, `okhttp3`, androidx/kotlin | Standard libraries | Unrelated. |

## Feature feasibility verdicts

1. **Unlimited Coin** — **Not supported.** Coin balance logic is inside
   `libil2cpp.so`; there is no local coin store in DEX to hook. Interfering
   with the (IL2CPP-side or server-side) currency is out of scope and out of
   Morphe's reach.
2. **Item Unlocking** — **Not supported.** No unlock/entitlement code exists
   in DEX; entitlements are enforced outside the patchable layer, and bypassing
   paid entitlements is prohibited regardless.
3. **Purchase Testing** — **Not supported.** Billing is the stock Play Billing
   Library with no app-side testing hooks in DEX. Google Play Billing and
   payment verification must not be modified.

## Conclusion

No verified, safe, game-specific DEX patch surface exists for Stickman Party
2.4.9.2. The repository therefore ships **no game patches** rather than
fingerprint guesses that would fail validation. Re-evaluate only if a future
game version moves relevant logic into DEX (e.g. a non-IL2CPP build or added
Java-side features) — and only against a Play-sourced APK.
