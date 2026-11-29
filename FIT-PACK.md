# 📐 Fit Pack — v3.3 (shipped with the 600 + 240 packs)

**Goal (Nathan's order):** every screen fits the device — phones and tablets — with no scrolling up and down to play.

## How it fits
- **Compact sizing tiers (auto):** a fit engine measures each screen when it opens. If it overflows, it steps up compact tiers (fit1 → fit2): smaller stage, grid cells, pizza, pet, scene, tighter padding — until it fits.
- **Landscape tablets (Fire HD 8, 1280×800):** two-column layouts — Hub becomes a dashboard (pet/map left, game cards right), Music splits stage + rhythm grid side by side, Pizza uses a true grid (order + pizza left, all 30 toppings + drinks + sauces right), Friends splits room + care panel.
- **Portrait tablets:** rhythm grid doubles up 2-across, picker rows become swipe strips, shop and letter board get their own contained scroll boxes.
- **Phones:** pickers (pets, snacks, toppings) become one-row swipe strips; the monster stage becomes a swipe strip; secondary tools (presets, tempo, song slots, beat challenge, quiz, scramble, quests, pet diary) tuck behind a **🎛️ More tools / 📜 Quests & more / 🛋️ Room & diary** button on each screen — one tap to open. As a final guarantee, a screen that still overflows is gently scaled to fit (never below 50%).
- **Extras stay one tap away** — nothing was removed, just tucked on small screens. On a big tall desktop screen everything shows at once.

## Verified
- All 6 screens × 4 viewports (1280×800 Fire, 800×1280 tablet portrait, 390×844 phone, 360×640 small phone): fits with no play-area scrolling, 61 FPS, zero errors.
- Full v3.2 feature regression (49 checks) passes on the fit build.
