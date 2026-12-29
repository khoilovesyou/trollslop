# TrollSlop

Private fork of [TrollFools](https://github.com/Lessica/TrollFools) with a native iOS interface, Terminus ANE kernel R/W and in-process tweak injection.

- UI: **pure Objective-C UIKit** with the **Blood dark/pink theme** restored — near-black background, layered dark cards (#141317/#1C1A20), hot pink accent (#FF2D55), compact native tab/navigation bars, inset grouped lists, SF Symbols with consistent sizing/alignment, Dynamic Type, accessibility labels, 44pt touch targets, reduced motion support and haptics. Layout follows [Erosion](https://github.com/jailbreakdotparty/Erosion) and UI/UX Pro Max rules. No WebView/Blood runtime, so there is no page/pinch zoom and no WebContent process to be cleared when switching apps.
- State: long operations hold a `UIApplication` background task and disable the idle timer; selected tab, search/filter, open app detail, picked plugin, options and operation result persist across relaunches. If the previous operation was killed mid-flight, the app reports that explicitly.
- Privilege layer (dual backend, iOS 27.0–27.2.1 / 24A–24B):
  - **Terminus KPF** backend (default on 24A builds, including iPhone12,5 24A437) with runtime kernelcache profile derivation plus a merged catalogue of **108 exact-build device profiles from Cyanide-terminus** (iPhone 12 through iPhone 18/Air/Duo, iOS 27.0/27.0.1/27.2/27.2.1, with 24A437/24A435 → 24A446 build aliases), ANE-subtype compiler-clone transport and sandbox extension tokens, ported from FilzaJailed27 3.7.3.
  - **Lara F2 backend** (`libkrw` F2 plane-ID + sealed Terminus templates, from [Ping-2o/lara-f2](https://github.com/Ping-2o/lara-f2)) with Ed25519-signed remote profiles (`lara-f2-profiles.pages.dev`), verified in-process with bundled OpenSSL Ed25519 and cached under `Library/Caches/offsets_profiles`. Used first on 24B / 27.2–27.2.1 builds and as a fallback whenever the local Terminus KPF init fails, giving profile-driven support across devices/builds covered by the lara-f2 offsets DB (39-bit classic and wide-VA/MTE profiles).
  - System/item offsets for APFS ownership and the bundle write window are taken from the active backend profile (`proc_p_fd`, `filedesc_fd_ofiles`, `vnode_v_data`, `vnode_v_name`, namecache offsets, etc.) instead of fixed constants.
  - 27.3+ fixes the ANE parser and KASLR disclosure and fails closed. iOS 18/26 exploits (e.g. Cyanide's separate chain) are not part of this backend yet.
- App bundle writes: FilzaJailed27 3.7.3 APFS fsnode ownership (`krw_apfs_take_ownership`) and the temporary Bundle vnode-name write window. The window is only opened when the kernel reports `KRWCapabilityCleanZeroWrite` (two-map zero route); other carriers get a clear error instead of an unsafe pointer write. Leftover windows are repaired on launch.
- Injection engine: native Objective-C port of TrollFools `InjectorV3` with in-process Mach-O load-command editing and ChOma/OpenSSL CoreTrust bypass. Signing follows the **TrollStore27 fastPathSign** sequence for iOS 27: ad-hoc `SecCodeSigner` re-sign preserving identifier/requirements/entitlements, then the CoreTrust multiple-signer bypass with matching App Store TeamIDs.
- Supports `.dylib`, `.framework`, `.bundle`, `.zip`, `.deb`; persistent plugin copies; eject/restore from backups. Dylib + resource bundle zips (e.g. `Flow_Messenger.zip`) copy `.bundle` to the `.app` root and dylibs/frameworks to `.app/Frameworks`, rewriting `CydiaSubstrate` load commands to the bundled path.
- Asset management: delete individual injected assets (including saved-only copies) with confirmation and immediate state sync. Assets referenced by a target Mach-O are safely removed by deleting their `LC_LOAD_DYLIB` command, re-signing the target, and rolling back to the clean backup if any step fails. Swipe-to-delete and per-row trash buttons both work.

## Layout

- `app-xct/src/main.m` — app delegate / window
- `app-xct/src/TrollSlopUI.[hm]` — native UIKit interface (boot gate, native tab bar, apps/search/filters, detail + options + asset management, live logs)
- `app-xct/src/TrollSlopBridge.[hm]` — serialized work queue, background tasks, live log store/observer, app cache, document picker
- `app-xct/src/TrollSlopInjector.m` — app scan/icons, Mach-O editing, in-process signing, inject/eject/asset deletion, ownership + bundle window
- `app-xct/src/TrollSlopCodeSign.[hm]` — in-process ad-hoc `SecCodeSigner`
- `app-xct/src/TrollSlopCtBypass.c`, `TrollSlopMachO.c` — CoreTrust bypass and load-command editor
- `app-xct/src/terminus/` — vendored Terminus/KRW/ownership/bundle-window stack
- `app-xct/src/lara/` — vendored lara-f2 F2/Terminus-template kernel R/W backend, signed-profile loader (`offsets_profile.m`) and Ed25519 verifier (OpenSSL)
- `THIRD_PARTY_NOTICES.md` — lara-f2 / Terminus / TrollStore27 attribution and licenses
- `vendor/LinkLibs` — linker settings for `-lz -larchive -lcompression`
- `scripts/build-xct.sh` — reproducible build on Termux
- `app-xct/Resources/` — icons, HWX templates, flattened helpers/libs

## Build

```sh
cd ~/why/TrollSlop
./scripts/build-xct.sh          # xct build + unsigned IPA
# output: dist/TrollSlop-24A437-unsigned.ipa
```

## Device install

1. Self-sign `dist/TrollSlop-24A437-unsigned.ipa` with your development cert/provisioning (`xct sign` signs every Mach-O in the bundle, including `Helpers/*`).
2. Open **TrollSlop** and keep it in the foreground while Terminus resolves KASLR/downloads the exact kernelcache on first run.
3. Pick an app → **Inject plugin…** → select `.dylib` / `.framework` / `.zip` / `.deb` → review options → **Inject**.
4. **Eject all plugins** restores `.trollslop.bak` backups and removes injected assets. To remove just one asset, use the trash button or swipe left on the asset row and confirm.

Logs stream live to the **Logs** tab (Terminus via `terminus_set_log_observer`, injector via `TSSetLogBlock`) and to `Documents/terminus-live.log` / `Documents/trollslop-live.log`. Clear truncates both files; Copy copies both.
