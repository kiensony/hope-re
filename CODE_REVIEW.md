# Code Review Report — hope-re

- **Date:** 2026-07-14
- **Revision reviewed:** `4b88245` (v2.2.3, branch `main`, clean working tree)
- **Scope:** Full repository — Rust/Tauri backend (`src-tauri`, ~2.4k LoC), Svelte 5 + TypeScript frontend (`src`, ~5.4k LoC), build/release configuration, CI workflows
- **Focus:** Memory leaks, common issues, logic errors, unoptimized code
- **Method:** Manual line-by-line review of every source file, with cross-layer contract verification (IPC command signatures, event names/payloads, encode/decode paths, release pipeline). Every finding below was verified against the actual code — no hypotheticals. `svelte-check` (0 errors, 0 warnings) and `eslint` both pass clean, so none of these issues are caught by the existing tooling.

**Overall:** The codebase is structurally healthy — clean module layout, consistent patterns, thoughtful touches (Git-LFS pointer detection, atomic temp-file renames, mostly disciplined listener cleanup). The findings below are ~30 verified issues ranked by severity.

---

## Summary

| # | Severity | Area | Finding |
|---|----------|------|---------|
| 1 | Critical | Config | Updater polls the wrong GitHub org — auto-update likely broken |
| 2 | High | Watermark | Custom-seed verification round-trip always fails |
| 3 | High | Protection | Tab switch destroys a running job's state; backend keeps running |
| 4 | High | Backend | CUDA never enabled on hybrid-GPU (Optimus) laptops |
| 5 | High | Security | Unsanitized release notes rendered via `{@html}` with CSP disabled |
| 6 | High | Protection | Default settings save JPEG bytes in `.png` files; alpha destroyed |
| 7 | High | UI | HTML5 drag-and-drop is dead on Windows builds |
| 8 | Medium | Backend | `f32::clamp` panic path on negative intensity |
| 9 | Medium | Backend | Hours of blocking CPU work on the tokio async runtime |
| 10 | Medium | Backend | ONNX session + GPU probe rebuilt on every run |
| 11 | Medium | Backend | SPSA hot loop copies each tile twice per inference |
| 12 | Medium | Backend | Model downloads: no timeouts, temp-file leak, fake integrity check |
| 13 | Medium | Frontend | Double-click "protect" leaks a Tauri listener + runs two jobs |
| 14 | Medium | Frontend | User cancel surfaces as "Protection failed" error |
| 15 | Medium | Watermark | Reset during a run doesn't cancel it; stale result resurrects |
| 16 | Medium | Watermark | Length recorded in UTF-16 code units vs UTF-8 bytes on backend |
| 17 | Medium | Watermark | "Perturbation Strength" slider is a dead control |
| 18 | Medium | Frontend | `useTheme()` instances diverge; matchMedia listeners leak |
| 19 | Medium | Backend | macOS GPU info always "N/A" (parse bug) |
| 20 | Medium | Cross-layer | Upload accepts `image/*` but backend parses only png/jpeg(/webp) |
| 21–30 | Low | — | See [Low-severity findings](#low-severity-findings) |

---

## Critical / High

### 1. Auto-update polls the wrong GitHub org — updates are likely broken for every installed copy

- **File:** `src-tauri/tauri.conf.json:46`
- **Category:** config / logic

The updater endpoint is `https://github.com/HopeADeff/hope-re/releases/latest/download/latest.json`, but CI (`.github/workflows/publish.yml`) publishes releases and `latest.json` to **this** repo (`HopeArtOrg/hope-re`), which is also where the model downloader looks (`src-tauri/src/onnx_integration/model_downloader.rs:8`). The README identifies `HopeADeff` as the original v1 author's account.

**Failure scenario:** Unless that URL is a transfer redirect, every installed app 404s on its update check — auto-update is silently dead. Even if a redirect exists today, it breaks (and the name becomes squattable) the moment the old name is reused; whoever controls it can serve a hostile manifest (binaries stay signature-protected, but update-DoS and malicious `notes` content — see finding 5 — become possible).

**Fix:** Change the endpoint to `HopeArtOrg/hope-re`.

### 2. Watermark "Test Signature Verification" always fails when a custom seed was used

- **Files:** `src/lib/components/functions/watermark-tab/embed-form.svelte:82-83,122-123`; `src/lib/components/functions/watermark-tab/extract-form.svelte`
- **Category:** logic

`embed-form` writes `wmState.useSeed` / `wmState.lastSeed`, but **nothing anywhere reads them** (verified by grep — the only other references are the store's own getters/setters). `extract-form` always runs the extraction with `seed: undefined`.

**Failure scenario:** User embeds with encryption key `12345`, clicks "Test Signature Verification" → the backend decodes with the *default* key → "No valid signature detected" on an image the app just signed. The security feature appears broken exactly when it is used.

**Fix:** In extract-form, mirror the existing prefill effects: when `wmState.useSeed` is set, set `useCustomExtractSeed = true; extractSeedValue = wmState.lastSeed`.

### 3. Switching main tabs destroys a running protection job's UI state — and the backend job keeps running, uncancellable

- **Files:** `src/routes/+page.svelte:37-41`; `src/lib/stores/use-protection.svelte.ts`; `src/lib/stores/use-image.svelte.ts`; `src-tauri/src/onnx_integration/protection/mod.rs:38`
- **Category:** logic / leak

`+page.svelte` unmounts `<GlazeTab/>` via `{#if activeTab === "glaze"}`. Unlike `use-watermark-state` / `use-model-download` / `use-updater` (module-level singleton `$state`), `useProtection()` and `useImage()` keep all state per component instance, and nothing cancels the Rust job on unmount.

**Failure scenario:** A user 40 minutes into a ~90-minute Nightshade run (`qualityPresets` advertises up to ~150 min) clicks "Signature Ink": the uploaded image, settings, progress, and the eventual result are all discarded (the mutation resolves into a dead observer), while `protect_image` keeps burning CPU/GPU with no UI to see or cancel it. The user can then start a *second* concurrent run — and both share one global `ProtectionState.is_cancelled` flag: the new run resets it to `false` (`protection/mod.rs:38`) and `cancel_protection` cancels everything at once.

**Fix:** Hoist protection/image state to module scope (the `use-watermark-state.svelte.ts` pattern), or keep both tabs mounted and toggle visibility; block or warn on tab switch while `isProcessing`. Backend: consider a per-run cancellation token/generation counter instead of one global flag.

### 4. CUDA is never enabled on hybrid-GPU (Optimus) laptops — protection silently runs on CPU

- **Files:** `src-tauri/src/system_info/gpu.rs:204-244` (Linux), `gpu.rs:97` (Windows); consumed by `src-tauri/src/onnx_integration/capabilities.rs:22,77`
- **Category:** logic / perf

GPU detection only ever examines the **first** GPU:

- Linux: the `lspci -v` loop takes the first "VGA compatible controller"/"3D controller" and `break`s inside that first device's block (on its `Memory at … size=` or blank line). On virtually every iGPU+dGPU laptop the Intel iGPU enumerates first (bus `00:02.0`), so the NVIDIA card is never seen.
- Windows: `factory.EnumAdapters1(0)` checks only adapter 0, which is frequently the iGPU on hybrid machines.

`has_nvidia_gpu()` then returns `false`, so `build_execution_providers()` never adds the CUDA EP.

**Failure scenario:** Every hybrid-laptop user (a very common artist setup) runs the entire SPSA pipeline on CPU — an order of magnitude slower — with no indication anything is wrong.

**Fix:** Enumerate *all* adapters/PCI devices and check any for "NVIDIA". Alternatively, drop the name-sniffing entirely and always push the CUDA EP: ort's EP registration falls back to CPU gracefully when CUDA is unavailable.

### 5. Update release notes rendered as unsanitized HTML in a privileged webview with CSP disabled

- **Files:** `src/lib/utils.ts:11-13`; `src/lib/components/updater/update-dialog.svelte` (`{@html renderedNotes}`); `src-tauri/tauri.conf.json:23` (`"csp": null`)
- **Category:** security

`parseMarkdown` is raw `marked.parse` — marked does **not** sanitize — and the result is injected with `{@html}` (the eslint config carries a dedicated override to permit this). CSP is disabled. The Tauri updater signature covers the *binary*, not the manifest's `notes` field, and the dialog auto-opens on the startup update check.

**Failure scenario:** Anyone who can edit the GitHub release JSON (compromised maintainer account, or finding 1's squattable endpoint) puts `<img src=x onerror="…">` in the notes → arbitrary JS executes inside the webview with access to `fs:allow-write-file`, `process:allow-restart`, and every app command, on every user's machine.

**Fix:** Sanitize the parsed output (e.g. DOMPurify) or render notes as plain text; set a real CSP regardless.

### 6. Default settings produce a `.png` file containing JPEG bytes — and destroy transparency

- **Files:** `src-tauri/src/onnx_integration/protection/encoding.rs:95-123`; `src/lib/stores/use-image.svelte.ts:35-44`
- **Category:** logic

`encode_image_to_base64` re-encodes as **JPEG** via `to_rgb8()` whenever `output_quality < 100` — the alpha channel is dropped (not composited). The default quality is 92 (`use-protection.svelte.ts:34`). The save dialog then hardcodes a `.png` filter and a `protected-….png` default filename regardless of the actual format.

**Failure scenario:** Any default-settings run: the user saves a file named `.png` whose bytes are JPEG (strict consumers and format-sniffing pipelines reject it), believing they exported lossless PNG. A transparent illustration comes back opaque.

**Fix:** Derive extension/filter from the data-URL mime in `handleDownload`; on the backend, keep PNG when the source has alpha (or composite deliberately and say so). Consider making the output format an explicit user choice.

### 7. HTML5 drag-and-drop is dead on Windows builds

- **Files:** `src/lib/components/ui/file-drop-zone/file-drop-zone.svelte.ts:32-45,158-175`; `src-tauri/tauri.conf.json` (window config)
- **Category:** logic / integration

The drop zone relies exclusively on HTML5 `ondrop`/`ondragover`. Tauri 2's `dragDropEnabled` window option **defaults to `true`**, which suppresses HTML5 drag events in WebView2 (per Tauri docs, it must be disabled to use HTML5 DnD on Windows). Nothing in the repo sets it to `false`, and no code listens to Tauri's native drag-drop events (`onDragDropEvent` — verified by grep).

**Failure scenario:** On Windows, dragging a PNG onto "Drop a sheet or click to browse" does nothing; only click-to-browse and paste work. The app's headline interaction silently fails.

**Fix:** Set `"dragDropEnabled": false` on the main window, or subscribe to `getCurrentWebview().onDragDropEvent()` and feed dropped paths into the upload pipeline. Related nit: `FileDropZoneState.ondrop` returns *before* `e.preventDefault()` when uploads are disabled, allowing default drop navigation where HTML5 DnD does work.

---

## Medium

### 8. `f32::clamp` panic path on negative intensity

- **Files:** `src-tauri/src/onnx_integration/protection/types.rs:52-57`; `spsa.rs:232`; `encoding.rs:70-72`; `algorithms.rs:8,17,26`
- **Category:** crash / robustness

`AlgorithmParams::validate()` only **warns** when `epsilon <= 0`, but `.clamp(-epsilon, epsilon)` panics when `epsilon < 0` (Rust asserts min ≤ max). Epsilon is `intensity × constant`. The frontend normalizes intensity to 0–1 today, but any negative value over IPC panics the tokio worker mid-run and the invoke promise never settles (the UI hangs). This area has crash history (#80, #81).

**Fix:** Make `validate()` reject `epsilon < 0`, or clamp intensity to `[0, 1]` inside `get_*_params`.

### 9. Minutes-to-hours of blocking CPU work runs directly on the async runtime

- **Files:** `src-tauri/src/onnx_integration/protection/mod.rs:32`; `src-tauri/src/blind_watermark/mod.rs:7,44`
- **Category:** perf / responsiveness

`protect_image`, `embed_watermark`, and `extract_watermark` are `async` commands whose bodies are 100% synchronous CPU work plus blocking `std::fs` I/O. Each run ties up a tokio worker thread for its full duration, stalling other commands/events scheduled there.

**Fix:** Wrap the pipelines in `tauri::async_runtime::spawn_blocking`.

### 10. ONNX session and GPU probe rebuilt from scratch on every run

- **Files:** `src-tauri/src/onnx_integration/protection/mod.rs:172`; `model.rs:12-51`; `gpu.rs:9-12`
- **Category:** perf

Every `protect_image` re-reads the model file from disk and rebuilds the ort `Session` (graph parse + Level3 optimization), and `build_execution_providers()` → `has_nvidia_gpu()` spawns `lspci` (Linux) or does COM+DXGI init (Windows) per call.

**Fix:** Cache the `Session` per model name in managed state (`Mutex<HashMap<…>>`); memoize GPU detection in a `OnceLock`.

### 11. SPSA hot loop copies each tile twice per inference

- **Files:** `src-tauri/src/onnx_integration/protection/spsa.rs:110-124`; `algorithms.rs:60-64,83-87,113-117`
- **Category:** perf

Per direction per iteration, `spsa_pgd_on_tile` allocates fresh `direction`, `plus_data`, `minus_data` vectors (~600 KB each), builds an `Array4`, and then `run_*_model` copies the whole tile **again** (`input.iter().copied().collect::<Vec<_>>().into_boxed_slice()`). At `SPSA_DIRECTIONS_PER_ITER = 4` that is 8 inferences and ~10 large allocations per iteration, times iterations (up to 750), times tiles. The arrays are standard-layout, so the second copy is pure waste.

**Fix:** Build the input `Tensor` directly from the plus/minus vectors (skip the intermediate `Array4`), and reuse scratch buffers across directions/iterations.

### 12. Model downloads: no timeouts, leaked temp files, and an integrity check that verifies nothing

- **File:** `src-tauri/src/onnx_integration/model_downloader.rs:68-88,138-208`
- **Category:** robustness / disk leak

Three related problems:

1. The reqwest client has no connect/read timeout — a stalled connection hangs `download_model` forever, progress frozen, and no cancel command exists for downloads.
2. On any error after temp-file creation, the uuid-named `<model>.onnx.tmp.<uuid>` file is never removed — every failed/interrupted attempt permanently leaks a partial file in the app-data models dir.
3. `verify_file_integrity` reads the entire model (potentially hundreds of MB) into RAM, computes a SHA256, and compares it against **nothing** — it just logs 16 hex chars. It also runs *after* the rename into the final path. Its only real check is "file not empty".

**Fix:** Add `.connect_timeout()` plus per-chunk `tokio::time::timeout`; delete the temp file on error and sweep `*.tmp.*` at startup; ship expected hashes alongside the release and actually compare (or delete the function).

### 13. Double-clicking "protect" leaks a Tauri event listener forever and launches two concurrent backend runs

- **File:** `src/lib/stores/use-protection.svelte.ts:78-104`
- **Category:** leak / logic

`handleProtect` has no re-entrancy guard, and between the click and `mutation.isPending` flipping there is an awaited IPC round-trip (`await listen(...)`). A second entry overwrites `progressInterval` with the new unlisten — the first listener is orphaned and stays subscribed for the app's lifetime — and two `protect_image` commands run concurrently in Rust (sharing the global cancel flag, see finding 3).

**Fix:** Guard at the top (`if (progressStatus === "processing" || mutation.isPending) return;` — `progressStatus` is set synchronously before the await, closing the race), and have `startProgressListener` call `stopProgressListener()` before assigning.

### 14. User-initiated cancel surfaces as "Protection failed"

- **Files:** `src/lib/stores/use-protection.svelte.ts:146-161,173-180`; `src/lib/components/functions/glaze-tab/glaze-form.svelte:36-46`
- **Category:** logic / UX

`resetProgress()` invokes `cancel_protection`; the in-flight `mutateAsync` then rejects with `"Protection cancelled"` and the generic catch sets `progressStatus = "error"` and toasts **"Protection failed"** — seconds after the UI said "All cleared". `glaze-form`'s `handleCancel` also fires `resetProgress()` as a floating promise (unhandled rejection if the invoke fails).

**Fix:** Recognize the cancelled case (flag or message match) and reset to idle silently; await and try/catch the cancel call.

### 15. "Reset Sheet" during an in-flight watermark run doesn't cancel it; the stale result resurrects

- **Files:** `src/lib/components/functions/watermark-tab/embed-form.svelte:56-117`; `extract-form.svelte` (same pattern)
- **Category:** logic / race

Reset is enabled while processing, and `handleEmbed`/`handleExtract` apply results unconditionally after `mutateAsync` (embed-form even runs ~1.4 s of scripted progress steps *before* the mutation starts, widening the window). After a reset, the discarded run's output pops back into the result slot with a success toast, `wmState.lastWatermarkLength` is set from the now-empty input (`"".length`), and `wmState.scannableImage` gets the discarded image. If the user uploaded a *different* image after reset, the old image's late result renders as the new image's output.

**Fix:** Track a run id (`const id = ++currentRun`), bump it in reset, and discard any result whose id is stale. (Or disable Reset while processing — but then provide real cancellation.)

### 16. Watermark length recorded in UTF-16 code units; backend expects UTF-8 bytes

- **Files:** `src/lib/components/functions/watermark-tab/embed-form.svelte:81,121`; `src-tauri/src/blind_watermark/mod.rs:51-52`
- **Category:** logic

The frontend stores `watermarkText.length` (UTF-16 code units) while Rust computes bit length from bytes (`get_wm_len(dummy.as_bytes())`), and embedding uses the actual UTF-8 bytes. Any non-ASCII signature — `©`, CJK, emoji — makes the auto-filled "Expected Signature Length" too small, so round-trip verification extracts truncated/garbled text and fails on an authentically signed image. The field label "characters" reinforces the wrong unit for manual entry. Also, `handleSendToScanner` re-reads the *current* input text, so editing after signing corrupts the recorded length.

**Fix:** Record `new TextEncoder().encode(watermarkText).length`, capture it inside the embed success path only, and label the field as bytes.

### 17. "Perturbation Strength" slider is a dead control

- **File:** `src/lib/components/functions/watermark-tab/embed-form.svelte:34,235,240`
- **Category:** logic

`watermarkStrength` is bound to a prominent slider but never sent anywhere — `EmbedWatermarkInput` (`src/lib/queries/watermark.ts`) and the Rust `embed_watermark` command have no strength parameter. Output at strength 100 is bit-identical to strength 10; the UI misrepresents the protection applied.

**Fix:** Remove the slider, or plumb a strength parameter through to the backend.

### 18. `useTheme()` instances diverge and leak matchMedia listeners

- **File:** `src/lib/stores/use-theme.svelte.ts:5-7,59-67`
- **Category:** logic / leak

Each `useTheme()` call creates its own `$state`, its own `LazyStore`, and registers a `prefers-color-scheme` change listener that is never removed. Two live instances exist (layout + header toggle); only the layout's runs `initTheme()`.

**Failure scenario:** Saved theme "dark", OS light → the toggle instance stays at `"system"`, shows the wrong icon, and the first click is a visual no-op. Worse: after toggling to "dark" via the header, an OS scheme change makes the layout's stale instance (`theme === "system"`) revert the UI to light while the persisted setting says "dark".

**Fix:** Make theme a module-level singleton `$state` with one `LazyStore` and one listener.

### 19. macOS GPU info is always "N/A"

- **File:** `src-tauri/src/system_info/gpu.rs:174,179-186`
- **Category:** logic

The chipset parse uses `split_once(":  ")` — **two** spaces — but `system_profiler` emits `Chipset Model: Apple M1` with one, so the name never parses and every Mac shows "N/A". Once fixed, a second bug surfaces: the `Metal`-line branch would parse `Metal Support: Metal 3` through `parse_vram` and report **3 MB** of VRAM.

**Fix:** Split on `": "`; restrict the VRAM branch to lines actually labelled VRAM.

### 20. Upload accepts `image/*` but the backend only parses png/jpeg (+webp for watermark)

- **Files:** `src/lib/components/ui/file-drop-zone` (`ACCEPT_IMAGE = "image/*"`); `src-tauri/src/onnx_integration/protection/mod.rs:64-68`; `src-tauri/src/blind_watermark/mod.rs:66-70`
- **Category:** logic / cross-layer contract

`decode_image` strips only `data:image/png|jpeg|jpg;base64,` prefixes (the watermark path additionally strips webp — the two are inconsistent with each other). A dropped GIF/BMP/AVIF/webp uploads with a success toast, then fails much later with the cryptic "Failed to decode base64: Invalid byte…".

**Fix:** Restrict the accept list to `image/png,image/jpeg,image/webp`, normalize to PNG on a canvas before invoking, or strip a generic `data:image/[^;]+;base64,` prefix on the Rust side (and align the two decoders).

---

## Low-severity findings

### Memory / resource retention

21. **Updater `Update` resources are never closed.** `check()` returns a rid-backed resource; with `staleTime` 5 min and default refetch-on-focus, replaced cache entries never call `.close()`, so Rust-side resources accumulate for the app's lifetime (`src/lib/queries/updater.ts:6-14`). Close the previous update in the `queryFn`, and/or disable `refetchOnWindowFocus`.
22. **`wmState.scannableImage` retains a multi-MB base64 string forever** and re-injects the old embed result into the verify tab on every remount, undoing resets and user uploads (`extract-form.svelte:50-54`, written at `embed-form.svelte:80`). Clear it on reset or after consumption.
23. **One image is held as ~4 simultaneous base64 copies** — TanStack mutation cache (`variables` + `data`, default 5-min gcTime), component state, module state — and every IPC round-trip inflates it ~33% as JSON (`src/lib/queries/protection.ts`, `watermark.ts`). Set `gcTime: 0` on these mutations; longer-term, use Tauri v2 raw-bytes IPC instead of base64 strings.
24. **`extract_watermark` allocates `"A".repeat(watermark_len)` from an untrusted `usize`** just to compute a bit length (`src-tauri/src/blind_watermark/mod.rs:51`) — a huge value allocates GBs before any image work. Compute arithmetically; cap the length. Related: `protect_image` has no dimension cap — a 100 MP input allocates ~1.5 GB of accumulators and an unbounded tile count (`tiling.rs:35-36`).

### Races / state machine gaps

25. **`startDownload` sticks `isDownloading = true` forever if `listen()` rejects** — the registration happens outside the try/finally that resets the flag (`src/lib/stores/use-model-download.svelte.ts:93-124`), permanently blocking retries; the auto-start `$effect` call is also a floating promise. Retry within 30 s also filters against stale `statusQuery.data`, re-requesting finished models that emit no progress events (row stuck at 0%).
26. **Unguarded success-reset `setTimeout`s** in both watermark forms blank the progress UI of a subsequent run started within 3 s (`embed-form.svelte:88-92`, `extract-form.svelte`); the store's guarded variant (`use-protection.svelte.ts:138-144`) still wipes a second run's banner early. Store and clear the timer handle.
27. **Seed input validation holes:** `Number("abc")` → `NaN` → JSON-serializes to `null` → silently embeds with the *default* seed while the user believes their key protects the mark; `""` sends seed 0; negative/fractional values fail `Option<u64>` deserialization with a raw serde error toast (`embed-form.svelte:72`, `extract-form.svelte:91`). Validate `/^\d+$/` and use `inputmode="numeric"`.
28. **FileReader race in `handleUpload`:** drop large file A then small file B quickly — A's `onload` can fire last and overwrite B (`src/lib/stores/use-image.svelte.ts:11-28`). Track the latest reader and ignore stale loads.
29. **`checkForUpdate` calls `fetchQuery` without a `queryFn`** (`src/lib/stores/use-updater.svelte.ts:33-36`). It works today only via query-core's fallback to a mounted observer's queryFn (verified in the installed 5.101.2 source, `query.cjs:215`); it breaks with `Missing queryFn` if the dialog/button ever become conditionally mounted. Pass `queryFn: () => check()` explicitly.
30. **Global cancellation flag races across runs:** each `protect_image` resets the shared `is_cancelled`; a second concurrent invoke un-cancels the first (`protection/mod.rs:38`). Frontend serializes today (but see findings 3 and 13). Use a per-run token/generation counter.

### Dead code / contract drift

31. **`create_ort_session` is dead and wrong:** never invoked by the frontend (verified by grep); builds a full ort session just to drop it; errors on CPU-only machines (`eps.is_empty()` → `Err`, inconsistent with `load_model`'s CPU fallback); accepts an arbitrary filesystem path from the webview (`src-tauri/src/onnx_integration/session.rs`). Remove it and its registration in `lib.rs`.
32. **`models_dir` contract mismatch:** the frontend type declares it (`src/lib/queries/models.ts:13`) but only the Android stub returns it (`onnx_stubs.rs:25`) — the desktop struct doesn't (`model_downloader.rs:23-27`). It's `undefined` at runtime on desktop; delete the field or add it to the Rust struct.
33. **Android aarch64 cannot compile:** `capabilities.rs` references `has_nvidia_gpu` inside its `cfg(linux|android)` block, but the import is gated to `cfg(windows|linux)` (lines 2-3), and `ort::ep::CUDA` requires the `cuda` feature, which the Android target doesn't enable (`Cargo.toml:87-94`). Split the cfg blocks.
34. **`get_inference_capabilities` advertises DirectML on Windows** (`capabilities.rs:126-131`) although protection deliberately never uses it (disabled with an explanatory comment) — misleading system info. `src-models/models/hope_config.json` is shipped in the repo but referenced by nothing.

### UI polish (functional, not cosmetic)

35. **Fullscreen image dialog keeps the previous zoom/pan when reopened** — including for a different image (`image-fullscreen-dialog.svelte:21-26`). Reset transform when `open` or `imageSrc` changes.
36. **Custom title-bar maximize icon desyncs from real window state** (drag-region double-click, Win+Up snap), and all three window-control buttons lack `aria-label`s; their promises are floating (`decoration/window-title.svelte:12-45`). Derive state from `appWindow.onResized` + `isMaximized()` with unlisten cleanup.
37. **`Dialog.Trigger` wraps `Button` → nested `<button>` elements** (invalid HTML, double tab stop, ARIA attributes on the wrong node) in `header/system-info-dialog.svelte:38-45`. Use the trigger's `child` snippet.
38. **"Last check" timestamp never updates:** `{new Date().toLocaleTimeString()}` has no reactive dependency (`system-info-dialog.svelte:150`); use the query's `dataUpdatedAt`.

### Bit-rot risks

39. **`wmic` is removed on Windows 11 24H2+** — the Windows GPU-name fallback (`gpu.rs:129-155`) is dead there; the DXGI path also silently returns `None` if `CoInitializeEx` fails (e.g. RPC_E_CHANGED_MODE on an STA thread). Prefer full DXGI adapter enumeration (finding 4) with a PowerShell/CIM fallback.
40. **The version lives in three files** (`tauri.conf.json`, `Cargo.toml`, `package.json`); model download URLs are built from `CARGO_PKG_VERSION` while CI tags releases with the tauri.conf version — drift means 404s (`model_downloader.rs:135-136`). Consider a single source of truth or a CI consistency check.

---

## What checked out clean

- Rust ↔ TS contracts: event names and payload shapes (`protection-progress`, `model-download-progress`), percent scales, settings field mapping (`intensity/100` → f32 0–1, snake_case), and model-name ordering all match exactly.
- Tiling/blending math: region coverage, overlap weights, bilinear edge handling, and the SPSA/perceptual-loss formulation are internally consistent.
- `use-model-download`'s progress listener is correctly cleaned up in `finally`; the dialog-plugin save → `writeFile` flow is correctly runtime-scoped.
- No `URL.createObjectURL` usage anywhere (data URLs throughout), so no revoke leaks.
- `svelte-check`: 0 errors / 0 warnings; `eslint`: clean.

## Suggested fix order

1. **#1** — one-line config fix; unbreaks auto-update for the installed base.
2. **#2 + #16** — watermark verification correctness (the feature is currently self-defeating).
3. **#6** — data integrity of saved files.
4. **#3 + #13 + #14** — protection run lifecycle (state loss, listener leak, cancel UX).
5. **#4** — order-of-magnitude perf win for hybrid-GPU laptop users.
6. **#5** — security hardening (sanitize + CSP), ideally alongside #1.
7. Backend robustness batch: **#8, #9, #10, #12**.

---

*Report generated by manual code review; every finding verified against the code at revision `4b88245`.*
