# Proton Authenticator Lite fork notes

Base: protonpass/android-authenticator @ ce6387c, versionName 1.4.0, variant
`fdroidProdRelease` (F-Droid flavor already excludes GMS, Sentry, telemetry,
Play review). Built 2026-12-20 in Mase's VM. Not committed, not pushed.

## Sizes (exact bytes)

- Baseline `assembleFdroidProdRelease`: **73,409,090 bytes** (70.01 MiB)
- Lite final: **26,981,841 bytes** (25.73 MiB)
- Reduction: **46,427,249 bytes = 63.24%**
- Final APK: `~/workspace/your_files/proton-authenticator-lite-v1.4.0.apk`
  sha256 `10ceb93560619054faf4e2708be0900cd07ad29aba3fa7dda0bc260959f6c487`
- Package `proton.android.authenticator.fdroid` (installs side-by-side with the
  official Play build), label "Proton Authenticator Lite", versionCode
  10400000, minSdk 27, targetSdk 36, native-code arm64-v8a only.
- Signed with the local debug key (same as upstream release config in this
  repo), APK Signature Scheme v2 verified, zipalign verified.

## Composition (compressed bytes in APK)

Baseline: lib/x86_64 21,225,816; lib/arm64-v8a 20,204,320;
lib/armeabi-v7a 18,102,304; res/ 5,735,607; dex 4,944,467;
resources.arsc 2,568,692; other 140,099; assets/ 51,899; META-INF 23,143.

Final: lib/arm64-v8a 20,204,320 (libgojni.so 14,157,592 =
gopenpgp; libproton_authenticator_common_mobile.so 4,068,712 = Rust TOTP/entry
core; libzxingcpp_android.so 1,746,848 = QR scan; libjnidispatch.so 176,520;
rest ~55k); dex 4,831,575; res/ 1,025,430; resources.arsc 491,904;
other 140,099; assets/ 57,589; META-INF 22,069.

Native libraries are stored uncompressed/page-aligned (extractNativeLibs
false), so APK size and installed size track each other; compressing them in
the APK would shrink the download but grow the installed footprint.

## Cuts applied

1. **arm64-v8a only** (`app/build.gradle.kts` defaultConfig clears the
   convention plugin's armeabi-v7a + arm64-v8a + x86_64). Target device is a
   Galaxy A07 (arm64). Saves 39,328,120 bytes of native libs. Applies to all
   flavors in this fork.
2. **English only + xxhdpi only** on the fdroid flavor
   (`resourceConfigurations = en, xxhdpi`; xxhdpi is the same choice as
   upstream's dev flavor). resources.arsc 2,568,692 -> 491,904; res/ shrinks
   with it. Indonesian dropped too, per Salang.
3. **R8 obfuscation on**: fdroid flavor no longer adds
   `fdroid-no-obfuscate.pro` (`-dontobfuscate`). Minify + shrinkResources were
   already on. Dex raw 11,765,048 -> ~10.81 MB.
4. **Onboarding background image recompressed**: `preview_authenticator`
   light+night PNGs (1,603,887 + 1,791,444 bytes, 1236x1460) overridden in
   `app/src/fdroid/res/drawable[-night]/` as 720px-wide WebP q80
   (62,664 + 63,800 bytes). App-module resources override the shared/ui
   library ones.
5. **Proton Core welcome illustrations recompressed**: `welcome_header_mail`
   (nodpi 207,008 + night-nodpi 600,862) and `vpn_welcome_globe`
   (xxhdpi 214,814) overridden in `app/src/fdroid/res/` as 720px WebP q78
   (5,172 + 16,222 + 94,618 bytes). These come from Proton Core auth UI.
6. **QA menu removed**: `features:qa:master` dependency dropped from
   `navigation`, its destination and the version-tap navigation removed from
   `SettingsNavigationGraph` (version tap is now a no-op). Small dex saving,
   no user-facing feature loss.
7. **META-INF/*.version excluded** from packaging (not read at runtime).
8. **Label** overridden to "Proton Authenticator Lite" in
   `app/src/fdroid/res/values/strings.xml`.

Each batch was rebuilt with `:app:assembleFdroidProdRelease` and succeeded:
batch 1 (cuts 1-4, 7, 8) -> 27,888,513 bytes; batch 2 (cuts 5, 6) ->
26,981,841 bytes.

## Cuts evaluated and rejected

- **Proton Core push / notification / userRecovery / humanVerification /
  featureFlag**: wired into app DI and initializers (PushEventListener,
  HumanVerificationInitializer, FeatureFlagRefreshStarter, etc.).
  Human verification can be required during login; feature flags can gate
  sync behaviour. Removing them risks breaking Proton account sync for a
  modest dex saving, so they stay.
- **Logs UI**: kept; small, and useful if sync misbehaves on device.
- **Issuer-icon downloads / Coil**: kept; it is a user-facing feature with an
  existing settings toggle.
- **QR scan (zxing-cpp 1.75 MB + CameraX)**: kept per requirements.
- **Dropping SourceFile/LineNumberTable keepattributes**: tiny saving, worse
  crash logs. Kept.
- **Compressing native libs inside the APK** (`useLegacyPackaging`): smaller
  download, larger installed size on a storage-tight phone. Rejected.
- **Stripping .so further**: already stripped (only libjnidispatch retains a
  small .symtab). libgojni is a Go binary; no safe further cut.
- **Screenshot tests**: not in the APK, nothing to cut.

## Build environment notes

- Needs JDK 21 (Paparazzi Gradle plugin requires JVM 21) although the app
  compiles to Java 17: `source ~/workspace/toolchain/env.sh`, then override
  `JAVA_HOME=~/workspace/toolchain/jdk21`. SDK platform android-36 was
  installed via sdkmanager.
- VM memory is tight (6 GB cgroup): default Gradle settings OOM-killed the
  daemon twice. Working flags: `-Dorg.gradle.jvmargs="-Xms256m -Xmx2560m"`,
  `-Dorg.gradle.workers.max=1`, `-Dorg.gradle.parallel=false`,
  `-Dkotlin.compiler.execution.strategy=in-process`,
  `-Dorg.gradle.vfs.watch=false`, and `-x lintVitalFdroidProdRelease`
  (lint does not affect the APK). R8 phase takes most of the ~11-12 min build.

## Verification

Done in VM: baseline and lite builds succeed; apksigner verify (v2, debug
key); zipalign check; aapt2 badging (package, label, version, min/target SDK,
arm64-v8a only); APK composition measured from the zip entries.

NOT done: on-device test. Salang should install it side-by-side, log in to
his Proton account, and confirm entries sync down and codes generate; also
spot-check QR scan, biometric unlock, and import/export. The welcome/onboarding
illustrations were recompressed, so glance at the login and onboarding screens
for obvious quality loss.

## Git diff stat (working tree, uncommitted)

```
 app/build.gradle.kts                               | 19 +++++++++++++++-
 navigation/build.gradle.kts                        |  1 -
 .../graphs/qa/QaMenuNavigationDestination.kt       | 25 ----------------------
 .../graphs/settings/SettingsNavigationGraph.kt     | 20 ++---------------
 4 files changed, 20 insertions(+), 45 deletions(-)
```

Plus untracked `app/src/fdroid/res/` (label override + 5 WebP overrides) and
this notes file.
