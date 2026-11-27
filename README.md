# GM1 LUT Opacity — strength cache (fix for the v0.2.4 UI lag)

A 209-byte add-on patch for the **Panasonic DMC-GM1** LUT port from
[flickering-star/lumix-firmware-research](https://github.com/flickering-star/lumix-firmware-research).
It restores usable **Opacity** (tick 1–9) by caching the blended table instead of
recomputing it on every frame.

> ⚠️ **Experimental. Flashing can brick your camera.** Tested on **one** GM1,
> internal revision **0110**, firmware 1.1. No independent recovery exists;
> stock restore needs a working updater. Use at your own risk.

This repository contains **no firmware, no decoded partitions and no files from
the upstream repository** — only the author's own patch source, a byte recipe and
this document. Get the official firmware and the upstream project yourself.

## Background

Upstream updater **v0.2.4** shipped GM1 Opacity, but it caused severe menu and
power-off lag, so **v0.2.5** removed Opacity entirely (upstream commit `bf0966d`).

Diagnosis on a real GM1 (v0.2.4 recipe rebuilt unchanged):

| State | Result |
|---|---|
| Native Standard style | no lag |
| LUT + Opacity 10 (100 %) | no lag — blending is skipped |
| LUT + Opacity 9 and below | severe lag |

Opacity below 10 runs `lut_strength_generate` (`0x407a2000`) on **every preview
frame**: 729 iterations × 63 instructions ≈ 46 k instructions plus a 2188-byte
copy, even when nothing has changed. GM5 uses the same function byte-for-byte,
so the lag is not a CPU-speed difference; the result is simply never reused.

## Fix

Each processing job keeps its last blend output in its scratch area
(`body+2316`, 2188 B) until the next blend. The patch stores a 16-byte key in the
unused `body[0..32)` area of the same job:

| Key word | Content |
|---|---|
| 0 | tag `0x4B43` · cell · percent |
| 1 | cell generation |
| 2, 3 | two running sums over the 2188-byte source table |

- **Hit** (all four match) → copy scratch → table, skip blending.
- **Miss** → clear key, run the original blend + copy, write key last.
- **Fail** → key stays cleared, original abort path.

No allocation, no static RAM, no SD/flash/UI access. All writes stay inside the
job body; its guard words are never touched.

## Recipe (`cache_v2_recipe.json`)

Apply **on top of the upstream v0.2.4 GM1 recipe output**, not on stock firmware.

| Row | Address | Length | SHA-1 before (v0.2.4 output) | SHA-1 after |
|---|---|---|---|---|
| C1 hook | `0x407f434a` | 33 | `d9cd47969a7e8ef2d87f07a9fc3b35d314d8a219` | `5b30048c59b152ef64d078be8883f8764b0959fb` |
| C2 body | `0x40740000` | 176 | `36d22b3270b8012ef57d476e725e79f086f1a1ee` (all `FF`) | `e725f6be1c978782aa9af1d1d38f55dbf1445379` |

Program offsets = address − `0x40000000`. **Refuse to patch if any "before"
SHA-1 differs.**

## Build order

1. Official `GM1__V11.bin`, SHA-256
   `3e8b4aab23f79db160cd016af0e466011f047add07bb7441c642f6b70df30d90`.
2. Upstream recipe at commit `358ab9036ec47b31ed920a52cbe79292fd2092a6`
   (`bf0966d^`), file `recipes/gm1-v11-luts.json`
   (SHA-256 `36880ae856b4ed0228e22731f1711d5adb2dcfe81d2ae0bc6f6db7c39da71e78`,
   id `gm1-0110-luts-producer-stack-1192e7b5`).
   Program result SHA-256 `2698d38dd1411361f81bddfb658296b4baf9f4ca5ef851a305229d850b70611e`.
3. This recipe (C1, C2) → program SHA-256
   `a2543e4171aa1afc22e375d8fdce13a45d0c29f3830cee5b6be763f7e106a5d9`.
4. Optional: upstream `apps/lumix_updater/languages.py` `apply_languages(program, "DMC-GM1")`
   (26 languages) → program SHA-256
   `66d9bf3d7d29b985335d390f48ab015f83be3594848d144ba6950075df834427`.
   It intentionally restores two v0.2.4 language-dispatch pointers
   (`0x403fade4`, `0x4037786c`) to stock values; this is expected.
5. Encode the SD container the same way upstream `firmware.build()` does.

Program hashes above cover the full decoded 9 MiB program component.

## Verification performed before flashing

- Every row's "before" SHA-1 checked; changed bytes vs. official firmware only
  inside declared rows.
- Header, CRC and component digests recomputed and checked by an independent
  parser; container token `GM1`.
- Both new ranges are `FF` in stock firmware and not reachable from the updater
  entry by direct calls.
- Decrypted program compared with the field-tested v0.2.4 build: only the 209
  patched bytes differ.

## Field result (one GM1, revision 0110)

- Opacity 9 and 5: lag gone; first blend after a change not noticeable.
- Colors match v0.2.4; switching cells and importing new LUTs update correctly.
- With step 4: all 26 languages selectable and kept after power cycle;
  saved LUT cells preserved.

Not tested: other revisions, GM1S, GM5 (which has its own working Opacity).

## Files

| File | Purpose |
|---|---|
| `cache_strength_v2.S` | Patch source (GNU as, `mn10300-elf`, `.am33_2`). Link `.text.hook` at `0x407f434a`, `.text` at `0x40740000`; `strength_generate=0x407a2000`, `native_memcpy=0x7bc781b2`, `capture_publish=0x407f436b`, `capture_abort=0x407f43ad`. |
| `cache_v2_recipe.json` | Addresses, before/after SHA-1 and the 209 new bytes. |

## Credits and license

- All LUT, Opacity and language work comes from
  [flickering-star/lumix-firmware-research](https://github.com/flickering-star/lumix-firmware-research).
  That project accepts no contributions, so this fix is published separately.
  It has no license file; nothing from it is redistributed here.
- Firmware belongs to Panasonic. Do not redistribute firmware or built images.
- This add-on: personal, non-commercial use only. Check rights with the upstream
  author and Panasonic before any commercial use or redistribution of builds.
