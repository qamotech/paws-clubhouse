# 🧭 STEADY PACK — v3.4 (2026-11-29)

Bug-fix release for two field reports from Nathan:
1. **"Screen jumping around a bit when I load it"**
2. **"Can't see top of Music section screen"**

## Root causes found (measured, not guessed)

- **Jumping:** the v3.3 fit engine re-ran on a stack of timers (300/500/1400 ms + 60/420 ms after every screen change), and every run *unwrapped the screen and stripped the compact tiers first*, then re-applied them across three animation frames. The screen visibly cycled full-size → compact → scaled, over and over. Measured: the hub title moved **79–311 px** during load depending on screen size.
- **Music top buried:** two stacked causes. (a) A line from the v3.2 pass auto-scrolled the rhythm grid into view 450 ms after opening Music — *after* the fit pass — pushing the back button and title off the top (at the Fire's screen size the screen ended scrolled 146 px down; on phones, all the way to the bottom). (b) The fit engine's unwrap/re-wrap cycles let the browser's scroll anchoring ratchet the scroll position down further. The Music screen's top was unreachable because the screen then hid its scrollbar overflow.
- **Bonus find:** measuring content height *through* the scale wrap (at wrap width) feeds back and inflates the scale — on phone Pizza this pushed 45 px of content off the bottom. Heights are now always measured at the screen's natural width.

## The fixes

- **Steady fit engine** — measure + apply in ONE synchronous pass: no animation-frame chain, no unwrap-first cycle, no reparenting unless the wrap state truly changes (so animations and swipe strips never reset). The correct fit is applied before the first paint; the old timer re-checks are now invisible no-ops.
- **Scroll anchoring off** on screens (`overflow-anchor:none`) and wrapped screens are pinned to `scrollTop = 0` — the top of every screen is always the top.
- **Removed the auto-scroll** into the rhythm grid (one-line patch to the v6 block + `v6b.js`).
- **Short-screen Music slim-down** (screens ≤700 px tall): stage dressing (FX, props, banner, subtitle) tucks away and the stage becomes a one-row swipe strip, so Music fits whole at the Fire's 853×533 CSS viewport without losing its top *or* bottom. Core controls — Play My Song, readout, volume, the full grid — stay on screen.
- Scale floor eased 0.50 → 0.42 with a 3% safety haircut so wrapped screens land fully inside with a few px to spare.

## Verification (on the exact shipped bytes)

- **Load stability:** hub title movement during load is now **7–18 px** total (was 79–311 px), first paint already fitted. The only remaining movement is a single ~15 px settle at ~1.4 s when the Golden Hour banner pops in.
- **Music screen:** back button sits **8 px below the screen top at all 5 tested sizes** (853×533, 1280×800, 800×1280, 390×844, 360×640), scroll position 0, and the wrapped content bottom lands **inside** the screen everywhere (−4 to −44 px).
- **Fit suite:** all 6 screens × 4 sizes fit (portrait tablets keep a short scroll on 3 screens, top always visible — same as v3.3); grid click + Bake button verified; **61 FPS**; zero errors.
- **Full feature regression:** passed, zero errors. Ban scan clean (no speechSynthesis, no reduced-motion). All 14 script blocks syntax-checked.

## Honest notes

- On very short screens the Music stage dressing is hidden (it's decoration; every control remains).
- Tablet portrait (800×1280) still scrolls a little on Music/ABC/Friends — it did in v3.3 too — but screens now always *start* at the top and stay there.
