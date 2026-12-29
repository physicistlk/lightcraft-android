# Changelog

## 2026-12-27 — Upstream 0.24.0

| | |
|---|---|
| APK | `lightcraft-0.24.0-arm64-v8a-20261227.apk` — 53.1 MiB — sha256 `08aa17935602bee6bd14c03ad6d6a250e990ab389a880779be40ef09d30f45b5` (built 2026-12-29, locally signed) |
| Upstream pin | `3fce8cc399e982319f362c7d819221fd1b379562` — tag `v0.24.0` |
| Package | `ai.storyteller.lightcraft` — versionName `0.24.0`, versionCode `16783360`, minSdk 26, targetSdk 35 |
| ABI | `arm64-v8a` only |
| ELF page alignment | `0x4000` (16 KB) — Android 16 compatible |
| APK sha256 | `08aa17935602bee6bd14c03ad6d6a250e990ab389a880779be40ef09d30f45b5` |

### Changed
- Re-ported to upstream `0.24.0` (source-only). Regenerated the patch from a pristine `git archive
  3fce8cc3…` tree plus `apps/` and `vendor/`; `git apply --check` passes.
- `apps/lightcraft-android/src/lib.rs` now calls `LightcraftApp::try_install_framework` before the
  first frame and `drain_ui_completions` before `raw_input_hook`, matching the v0.24.0 desktop shell.
- `vendor/winit` rebased onto upstream's v0.24.0 pin `60d49bec` (its Android backend is byte-identical
  to `a517b384`) plus the shared Android physical-mouse/scroll patch; `Cargo.toml` and `Cargo.lock`
  match the pinned lock with `winit = { path = "vendor/winit" }`.
- Port patch rebased onto upstream's moved files (the Export dialog's folder row moved from
  `dialogs.rs` to `dialogs/export/core.rs`; the Settings General library controls moved inside
  `general.rs`; the curve preset buttons now use `preset_item`), preserving the Android picker intents.

## 2026-12-02 — Upstream 0.22.0

| | |
|---|---|
| APK | `lightcraft-0.22.0-arm64-v8a-20261202.apk` — sha256 `83f7892801406c67145593ee74dadb5c1fb33233e47cf441ce1e5d418e61afaa` (built 2026-12-02, locally signed) |
| Upstream pin | `84fad67b66816941bd8b35adf86f60ec5155413c` — tag `v0.22.0` |
| Package | `ai.storyteller.lightcraft` — versionName `0.22.0`, versionCode `16782848`, minSdk 26, targetSdk 35 |
| ABI | `arm64-v8a` only |
| ELF page alignment | `0x4000` (16 KB) — Android 16 compatible |

### Changed
- Re-ported to upstream `0.22.0` (major bump). Port patch re-applied against the new tag and
  regenerated; the port keeps file pickers, share intents, clipboard, text input/IME and mouse
  buttons, plus the vendor/winit physical-mouse fix (an external mouse's right button is a real
  secondary click).

## 2026-11-18

- Rebuilt the signed APK with the shared `vendor/winit` fix: **a physical mouse's right button is a
  real secondary click**, and long-press-to-context-menu no longer applies to a mouse. Android
  reports a mouse through the same motion events as a finger, and winit flattened every one of them
  into a `Touch`, so egui treated a mouse as a touch screen: the right button arrived as a plain
  tap and a long press was the only route to a context menu. `vendor/winit/src/platform_impl/android/mod.rs`
  now reports `CursorMoved` + `MouseInput` when the motion event's source is `Source::Mouse` /
  `Source::MouseRelative` or the pointer's `tool_type()` is `ToolType::Mouse`, diffing `button_state()`
  so each button change is delivered exactly once. Finger input keeps the old touch path unchanged.
- No upstream update this round: still lightcraft **v0.21.1** (`361e3bc0c`). Artifact:
  `lightcraft-0.21.1-arm64-v8a-20261118.apk`, 27.1 MiB, sha256
  `c1e5b61e97a9e5063eef65e97208b1a70c5573958c4244df95ba97634f9e3fb4`.
- This port moved from the `storytold/winit` git dependency (rev `a517b384`) to the same vendored,
  patched winit every other port uses: `winit = { path = "vendor/winit" }`, and the repository now
  carries `vendor/winit/` next to the shell crate. The regenerated patch therefore gained a
  `Cargo.toml` hunk (it had none before) and its `Cargo.lock` hunk drops the git `source` line for
  `winit 0.30.13`; `apps/` and `vendor/` stay out of the patch, as in every earlier round.
- The port patch applied cleanly to v0.21.1 with `git apply -3` and **nothing had to be re-ported by
  hand**; `pick.rs` (`ask_inline` / `take_inline`) survived (`grep -c ask_inline` → 7).
- `cargo check -p lightcraft-android --target aarch64-linux-android` clean (one pre-existing
  dead-code warning in `prefs_watch`). APK verified by hand (the port has no Linux verifier):
  `aapt2 dump badging` → `versionName 0.21.1`, `native-code: 'arm64-v8a'`, minSdk 26, targetSdk 35;
  `apksigner verify --verbose --print-certs` → v2 and v3 true, signer
  `CN=LightCraft Android Local Test`; `unzip -l` → `lib/arm64-v8a/liblightcraft.so`;
  `llvm-nm --dynamic` on the packaged `.so` → `android_main` and `ANativeActivity_onCreate`
  exported; `llvm-readelf -lW` → all four LOAD segments `Align 0x4000`.
- Regenerated patch re-checked against a pristine `v0.21.1` archive plus `vendor/`:
  `git apply --check` → `PATCH APPLIES CLEAN`.

## 2026-11-12

- Re-ported to upstream lightcraft **v0.21.1** (`361e3bc0c`, the release that carries the 0.21.0
  feature bump plus a patch update) and rebuilt the signed APK:
  `lightcraft-0.21.1-arm64-v8a-20261112.apk`, 27.1 MiB, sha256
  `012cd83891cfe2d201288191058739033e838309416b94b76e5ee7fbafb5a046`.
- The port patch applied cleanly to v0.21.1 with no conflicts and **no hand re-port**: all eight
  port call sites still live in the same files, and 0.21.0 added no new synchronous-picker call
  sites that would need the background-picker gate widened.
- The shipped patch was compared against the live `git diff HEAD` before resetting — they were
  byte-identical, so no staged hunk was missing this round; `pick.rs` (`ask_inline` /
  `take_inline`) is in the regenerated patch (`grep -c ask_inline` → 7) and was recovered intact.
- `cargo check -p lightcraft-android --target aarch64-linux-android` clean (one pre-existing
  dead-code warning in `prefs_watch`). APK verified by hand (the port has no Linux verifier):
  `aapt2 dump badging` → `versionName 0.21.1`, `native-code: 'arm64-v8a'`, minSdk 26, targetSdk
  35; `apksigner verify` → v2 and v3 true, signer `CN=LightCraft Android Local Test`;
  `llvm-nm` on the packaged `.so` → `android_main` and `ANativeActivity_onCreate` exported;
  every LOAD segment `0x4000`-aligned.
- Regenerated patch re-checked against a pristine `v0.21.1` archive: `git apply --check` →
  `PATCH APPLIES CLEAN`.

## 2026-11-09

- Re-ported to upstream lightcraft **v0.20.0** (`192ff729`) and rebuilt the signed APK:
  `lightcraft-0.20.0-arm64-v8a-20261109.apk`, sha256
  `0c8b138e924fcf4f164d47f656ed9b36f50eb095d8f1e69d33baf8bef8f56323`.
- The port patch applied cleanly to v0.20.0; no hunk had to be moved or rewritten by hand this
  round (all eight port call sites still live in the same files as v0.19.0).
- Fixed the canonical patch itself: it had been generated with plain `git diff`, which left out the
  staged `crates/ui-egui/src/pick.rs` change (`ask_inline` / `take_inline`). It is now produced with
  `git diff HEAD` and carries that hunk, so a fresh apply to v0.20.0 gives a buildable tree.
- `cargo check -p lightcraft-android --target aarch64-linux-android` clean (one pre-existing
  dead-code warning in `prefs_watch`); APK verified: versionName `0.20.0`, `native-code:
  'arm64-v8a'`, signed with the local test key.

## v0.1.0 — first published port (LightCraft 0.6.0)

| | |
|---|---|
| APK | `lightcraft-0.6.0-arm64-v8a.apk` (21.3 MB) |
| sha256 | `90199f68dff6c0344356a410161eb40e852a913ecc028ce825ee3bb177fffb7f` |
| Built from | upstream `storytold/lightcraft` @ `76b5377868d912db69a777bda253a5b1b96b22bd` + `patches/0001-lightcraft-android-port.patch` + `apps/lightcraft-android/` |
| Package | `ai.storyteller.lightcraft` — versionName `0.6.0`, minSdk 26, targetSdk 35 |
| ABI | `arm64-v8a` only |
| Signature | throwaway local test key, not an official key |

### In this release

- Android shell crate: NativeActivity entry point, a `Services` implementation filling the app's
  asynchronous picker, a file logger, preferences written while the app runs (atomic), modifier-key
  synthesis, an Activity that is not recreated on configuration change, launcher icon and the
  edge-to-edge theme variant.
- **The file dialogs work.** The shell registers `Services::picker`, and every `pick::ask` call site
  was read and confirmed to reach it; the capability gates that looked only at a synchronous slot were
  widened, and the export dialog's folder button and the import review's copy-to folder go through the
  app's own `ask_inline` pair, so no menu item draws a button that does nothing.
- **HEIC opens** — `heif` is a default feature here (upstream's own photo-format gap), proven by
  decoding libheif's `example.heic` into a real PNG rather than by compiling.
- **`File ▸ Quit` ends the process** rather than leaving a stale close request that looks like a hang
  and cannot be reopened until the app is cleared from Recents.
- **Settings are actually saved.** The shell creates its settings folder before installing the writer:
  `prefs_watch` writes its temporary file *inside* the destination folder, so a missing one was an
  `ENOENT` every two seconds and no preference was ever persisted. Found by running the app in the
  emulator, not by building it — see `docs/PORT-NOTES.md`.
- A fresh install is usable: `HOME` points at the app sandbox (Android sets neither `HOME` nor
  `USERPROFILE`, which otherwise dead-ended on "There is no home folder to keep the library in"), and
  a new library is seeded with the demo photos.

### Known issues

See *Known gaps* in the [README](README.md) and [`docs/PORT-NOTES.md`](docs/PORT-NOTES.md).
## 2026-11-05

- Port updated to lightcraft v0.18.1.
