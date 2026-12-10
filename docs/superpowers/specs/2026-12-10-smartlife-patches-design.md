# Smart Life patches — design

Date: 2026-12-10 · Status: approved by owner in chat

## Intent

The owner turns their desktop PC on from outside the house with an ELIVCO smart plug (Tuya-based)
plus the BIOS setting `AC BACK = Always On`: plug off, wait about 10 seconds, plug on, and the PC boots.
They control the plug with the Smart Life app (`com.tuya.smartlife`). They want their own patched
Smart Life build that:

1. removes ads and recommendation surfaces,
2. adds a one-tap **PC power-on** action (plug off → about 10 s → plug on),
3. carries the look of their Griffin (BitChord) app.

## Goals / non-goals / anti-goals

- Goals: the three features above. Patches are delivered as a Morphe patch bundle (`.mpp`), applied
  through Morphe Manager on the phone or Morphe Desktop on the PC.
- Non-goals: redesigning Tuya device panels. Those are mini-apps (RN/H5) that Tuya serves at
  runtime, so only native app chrome is themed.
- Anti-goals (a failure even if the build works):
  - patched app cannot log in or control the plug;
  - the PC button cuts power to a running PC without the owner meaning it (it must ask for
    confirmation first);
  - bundling Apple's SF Pro fonts in the repo (licence problem). Use Pretendard (OFL) instead.

## Constraints

- Built from `MorpheApp/morphe-patches-template` (patcher 2.8.2, Gradle plugin 2.3.0). Patches in
  Kotlin, extension code in Java (min API 26).
- Re-signing changes the APK signature. The **signature-spoof** ("Identity Crisis") patch makes local
  PackageManager checks see the original signature. This is the official Morphe universal patch
  `all/misc/fix/spoofsignature` — it is reused directly from the official source in Morphe Manager, NOT
  duplicated into this bundle (less code, audited, and Manager merges patches across sources in one run).
- **Login is Google sign-in** (owner, 2026-12-10). Google OAuth verifies the app's real signing
  certificate server-side via Play Services, which a local signature spoof does not change, so Google
  login may still fail after re-signing. Stage 0 is the test. If it fails, microG (GmsCore support) is
  the fallback — but the official GmsCore patches are hardcoded for YouTube/Music/Reddit, so a Smart Life
  version has to be built from the decompile (Task 4 recon), and only then.
- microG (Morphe GmsCore) covers Google sign-in and push only; it does not
  fix the Tuya signature check. Add it only if stage 0 shows that Google services break after
  re-signing.
- NOTICE §7c: the project name must not be "Morphe". The bundle is named "Daechil Smart Life Patches".
- The repo starts private. Bundles are side-loaded as `.mpp` until the owner makes it public.

## Approaches considered

| Approach | Trade-off | Decision |
|---|---|---|
| Morphe patch bundle (this repo) | Reuses Morphe signature spoof and GmsCore; must follow app updates through fingerprints | **Chosen** |
| Separate companion app calling the Tuya cloud OpenAPI | Needs a Tuya IoT developer project that must be renewed regularly; no ad removal | Rejected |
| Smart Life Tap-to-Run scene plus a widget | Zero code, but no ad removal and no theme | Offered as a fallback only |

## Stages

0. **Feasibility.** Patch the stock APK with only "Spoof signature" (plus GmsCore if needed). Log in
   and toggle the plug. If this fails, stop and rethink.
1. **Ad/recommendation removal.** Find the ad/banner/popup loaders by decompiling (jadx) and stub
   them through fingerprints.
2. **PC power-on.** Extension code calls the app's own logged-in device SDK
   (`ThingHomeSdk`/`TuyaHomeSdk` `newDeviceInstance(devId).publishDps`): switch DP off, wait 10 s,
   switch DP on. The entry point is a home-screen shortcut or a button, behind a confirmation dialog.
   The device id is chosen once in a picker and stored.
3. **Griffin theme.** Override colour resources and the theme toward Griffin's palette
   (black/white, surface `#0D0D0F`, variant `#1C1C1E`, outline `#2C2C2E`, secondary text `#8E8E93`),
   with Pretendard as the font.

## Left to the builder

The exact class names and fingerprints (the app is obfuscated), which DP id switches the plug
(usually `1`), and where the PC button lives in the UI.
