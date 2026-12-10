# Stage 0: Repo Setup and Feasibility Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Turn the template into the "Daechil Smart Life Patches" bundle that builds, and prove that a re-signed Smart Life can still log in and switch the plug.

**Architecture:** This plan covers only stage 0 of the spec. Stages 1–3 (ads, PC button, theme) need class names that only a decompile can tell us, so Task 4 collects those as recon notes and each of those stages gets its own plan afterwards.

**Tech Stack:** Morphe patches template (patcher 2.8.2, Gradle plugin 2.3.0), JDK 21, Morphe Desktop 2.6.3 (`morphe-desktop-2.6.3-all.jar`), official Morphe patches 2.5.0 (`patches-2.5.0.mpp`), jadx, adb.

**Spec:** `docs/superpowers/specs/2026-12-10-smartlife-patches-design.md`

## Global Constraints

- Bundle name: `Daechil Smart Life Patches`. "Morphe" never appears as the project name (NOTICE §7c).
- Target app: Smart Life, package `com.tuya.smartlife`.
- Work on branch `dev`. Commit messages use `feat:` / `fix:` / `chore:`.
- No SF Pro font files in the repo.
- The repo stays private. Never commit APKs, decompiled sources, keystores or `morphe-signing.key`.
- Tools and APKs live outside the repo, in `C:\Users\USER\smartlife-work\`.

## Review Focus

- **Installing over the stock app fails** because the signatures differ. The owner must uninstall stock Smart Life first; plug state and scenes live in the Tuya cloud and survive this. Task 3 says so before installing.
- **The APK is a split bundle (APKM/XAPK) rather than one APK.** `Compatibility.apkFileType` must match what APKMirror serves. Task 2 records the real type.
- **Login works but the device list is empty, or control fails.** A partial signature failure still counts as a failure. Task 3 checks both plug ON and plug OFF.
- **Google sign-in or push breaks after re-signing.** This is the only trigger for adding GmsCore (microG). Task 3 records whether it happens.
- **The template example patch is left in the bundle.** Morphe Manager would then list a bogus "Example Patch". Task 1 checks the built patch list.

---

### Task 1: Repo identity and a clean build

**Files:**
- Modify: `settings.gradle.kts:1` (`rootProject.name = "smartlife-patches"`)
- Modify: `patches/build.gradle.kts` (`group = "app.daechil"`, `about { name = "Daechil Smart Life Patches"; description = "Patches for Smart Life (Tuya)"; source = "git@github.com:Daechil/smartlife-morphe-patches.git"; author = "Daechil"; contact = "na"; website = "https://github.com/Daechil/smartlife-morphe-patches"; license = "GPLv3" }`)
- Modify: `extensions/extension/build.gradle.kts` (`namespace = "app.daechil.extension"`)
- Delete: `patches/src/main/kotlin/app/template/patches/example/`, `extensions/extension/src/main/java/app/template/extension/ExamplePatch.java`
- Move and rewrite: `patches/src/main/kotlin/app/template/patches/shared/Constants.kt` → `patches/src/main/kotlin/app/daechil/patches/shared/Constants.kt`
- Modify: `README.md` (About section: what the bundle does, a link to the spec, and "side-load the .mpp while the repo is private")

**Interfaces:**
- Produces: `app.daechil.patches.shared.Constants.COMPATIBILITY_SMART_LIFE: Compatibility` (`name = "Smart Life"`, `packageName = "com.tuya.smartlife"`, `appIconColor = 0xFF6A00`, `targets = listOf(AppTarget(version = null, isExperimental = true))`). Task 2 pins the version and `apkFileType`.

- [ ] **Step 1:** Apply the file changes above. Keep `util/PatchListGenerator.kt`.
- [ ] **Step 2:** Run `.\gradlew.bat buildAndroid generatePatchesList`. Expected: BUILD SUCCESSFUL, `patches/build/libs/patches-1.0.0.mpp` exists, and `patches-list.json` contains no "Example Patch".
- [ ] **Step 3:** Commit `chore: set up Daechil Smart Life Patches identity` and push `dev` (`git push -u origin dev`).

### Task 2: Get the inputs (APK and tools)

**Files:**
- Modify: `patches/src/main/kotlin/app/daechil/patches/shared/Constants.kt` (pin the real version and `apkFileType`)
- Create outside the repo: `C:\Users\USER\smartlife-work\{apk,tools}\`

- [ ] **Step 1:** Get Smart Life. Either the owner connects the phone over USB (`adb shell pm path com.tuya.smartlife`, then `adb pull` every listed split), or the owner downloads it from APKMirror. Expected: `apk\` holds `base.apk` (plus splits if any). Record `versionName` from `aapt2 dump badging base.apk`.
- [ ] **Step 2:** Download `morphe-desktop-2.6.3-all.jar` (`MorpheApp/morphe-desktop` releases) and `patches-2.5.0.mpp` (`MorpheApp/morphe-patches` releases) into `tools\`, and install jadx into `tools\jadx\`. Expected: `java -jar tools\morphe-desktop-2.6.3-all.jar --help` prints usage.
- [ ] **Step 3:** Set `AppTarget(version = "<recorded versionName>")` and `apkFileType` (APK if there is one file, APKM if split) in `Constants.kt`. Rebuild (Task 1 Step 2 command). Commit `chore: pin Smart Life <version>`.

### Task 3: Feasibility check with signature spoof only

**Files:**
- Modify: `docs/superpowers/specs/2026-12-10-smartlife-patches-design.md` (append a "Stage 0 result" section)

- [ ] **Step 1:** Patch with the official bundle, enabling only "Spoof signature". Run `java -jar tools\morphe-desktop-2.6.3-all.jar` in CLI mode with `patches-2.5.0.mpp`, the Smart Life APK, and only `Spoof signature` enabled. Check the flags with `--help` first. Expected: `smartlife-spoofed.apk` is produced.
- [ ] **Step 2:** Tell the owner that stock Smart Life must be uninstalled first, and wait for an OK. Then `adb uninstall com.tuya.smartlife` and `adb install smartlife-spoofed.apk`.
- [ ] **Step 3 (owner):** Log in, confirm the ELIVCO plug is in the list, switch it OFF and then ON from the app, and check that a push notification arrives. Record each item as pass or fail.
- [ ] **Step 4:** Write down the outcome, then commit `chore: record stage 0 result`:
  - If everything passes, record it.
  - If only Google login or push fails, record "needs GmsCore" and plan a GmsCore task.
  - If login or control fails, record the exact error and stop. The spec has to be revised with the owner.

### Task 4: Recon notes for stages 1–3

**Files:**
- Create: `docs/recon/smartlife-<version>.md` (notes only, no decompiled code)

- [ ] **Step 1:** Run `tools\jadx\bin\jadx.bat -d C:\Users\USER\smartlife-work\src apk\base.apk`. Expected: a sources tree.
- [ ] **Step 2:** Record in the recon file:
  - (a) ad, banner, popup and recommendation loaders: search for `ad`, `banner`, `splash`, `recommend`, `mall`, and the strings shown on those screens;
  - (b) the device SDK entry: `ThingHomeSdk` or `TuyaHomeSdk`, `newDeviceInstance`, `publishDps`;
  - (c) theme colour resource names and the app theme style.
  
  For each, record the class, method, signature and a unique string or literal usable as a fingerprint filter.
- [ ] **Step 3:** Commit `chore: add Smart Life recon notes`. Hand back to the owner to plan stages 1–3.
