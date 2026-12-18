# Smash Ultimate code-mod experiment

Base: Peanuts Native main (2026-12-17). This branch is separate from main and is not an upstream contribution.

Issue: https://github.com/igawa6/peanuts-native/issues/1924
The reported Skyline and Ozone crash happens before ARCropolis starts, with missing code-memory SVCs. This patch implements the common libnx code-memory paths for hook packs:
- 0x4B / 0x4C: create and control an owner RW view and a slave RX view, backed by a process-local memfd.
- 0x77 / 0x78 and 0x73: map, protect and unmap the alternate JIT view.
- 0x16: close the experimental code-memory handles after views are unmapped.
- QueryMemory describes active views and borrowed sources; a bounded, reserved near-code region precedes the loader's stand-in rtld.
- The obsolete GetInfo type 19 reports InvalidEnumValue in hook packs (modern Horizon version probing).

The existing hook-pack gate stays in place. Only known guest reservations can be replaced; no RWX mappings or arbitrary host-address MAP_FIXED. This is a first experimental implementation, not a claim of full Skyline/Ozone or plugin compatibility. It uses the existing host's logical borrow/copyback model; not a full Horizon kernel implementation. A host-page-aligned range is required. The original 4 KiB view limitations remain relevant on 16 KiB devices. The patch does not solve hooks on moved instructions, NRO-specific hooks, or any game-specific plugin failures.

## Test status and build
A focused Linux harness compiled the new JIT dispatch and state logic with actual shared mappings and verified separate RW and RX views, shared bytes, handle errors, unmap/copyback and process-code permission changes. The repository's t_svc_memory fixture also adds an integration test. The Android build and a real-device boot have not yet been verified.

Build an APK that installs alongside the original, and includes only Smash Ultimate:
```sh
zsh android/ondevice/build.sh <work-dir>
cd android/app
./gradlew -PnxApp=peanuts -PnxAppId=peanutssmash -PnxGames=01006A800016E000 -PnxKits=bundled -PnxPackStage=<work-dir>/stage '-PnxLabel=Peanuts Smash Experimental' apk
```

Use your own locally stored game files. Start with an unmodded 13.0.5 pack, then the compatible mod loader alone, then ARCropolis and a simple skin, then Smashline and a single custom character. Export the game log if a test fails; include the device, driver, build ID and last SVCs. Never upload game files, keys, packs, or decrypted modules. No game assets are included in this branch or its APK.
