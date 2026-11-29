# ✨ 24 IMPROVEMENTS — v3.5 (2026-11-29)

Built on v3.4 (Steady Pack). Exactly 24, each verified in the running game.

## 🖥️ UI (1–6)
1. **Live stat chips** — every game screen's title now carries a chip with its live stat: 🍕 pizzas served, 🔤 ABC rounds, 🎵 songs saved, 😼 cat knocks, 💖 friend happiness %.
2. **Wallet pill pop** — when ⭐/🪙/🍪 change, that pill pops with a little scale-and-tilt animation so kids see exactly what they earned.
3. **Star-map milestone pulse** — reached milestones glow gold; the *next* milestone pulses so there's always a visible goal on the hub map.
4. **Rank progress bar** — a rainbow progress bar under the club rank line fills toward the next star milestone.
5. **Toast icons** — plain-word celebration messages automatically get the right icon (🪙 coins, ⭐ stars, 🍪 snacks, 📜 quests, 🎵 songs).
6. **Quest reroll** — a 🔀 button on the Quest Board swaps one unfinished quest for a fresh one, free once a day.

## 🎮 Gameplay (7–12)
7. **Hot-streak pizza tips** — every 3rd pizza served earns a +5 🪙 tip with a confetti pop.
8. **ABC daily five** — every 5 ABC rounds in a day earns +1 ⭐.
9. **First-song composer bonus** — the first song saved each day earns +1 ⭐.
10. **Mischief combo bonus** — every time the cat's combo crosses a ×5 milestone, +2 🪙.
11. **Best-friend mood bonus** — walk into Friends with all three needs at 80+ and earn +3 🪙, once a day.
12. **Quest-claim celebration** — claiming a quest reward now bursts confetti with the coin sound.

## 🌊 Fluidity (13–18)
13. **Screen enter transition** — screens fade-and-rise in smoothly on every switch.
14. **Monster stagger pop-in** — the 12 stage monsters bounce in one-by-one when the Music screen opens.
15. **Topping tap pop** — tapping a topping pops it and wiggles the pizza.
16. **Confetti engine** — one shared, capped confetti burst (⭐🪙🎉✨💜🍕) powering all celebrations, including clubhouse milestone rank-ups.
17. **Game-card shine sweep** — hub game cards get a slow light sweep so the menu feels alive.
18. **Pet idle bob** — your Clubhouse Friend gently bobs in the room instead of standing frozen.

## 🎨 Graphics (19–24)
19. **Live monster spotlight + beat pulse** — monsters that are singing glow gold, and the stage pulses on every sequencer step.
20. **Light-cone color cycle** — the stage spotlights slowly shift hue while they sway.
21. **Oven glow** — the pizza glows warm orange-red while it bakes, clearing when it's served.
22. **Badge shine sweep** — badges in the Badge Case get a periodic shine sweep.
23. **Hub pet golden aura** — your hub pet's face breathes a soft golden glow.
24. **Twinkling hub stars** — 14 little stars twinkle across the clubhouse sky.

## Notes
- All bonuses use the game's own `award()` and save through the normal save path; daily bonuses are date-guarded so they can't be farmed by re-entering screens.
- Nothing here touches the fit engine, the banned-tech rules (no speech, no reduced-motion), or any game data — old saves load unchanged, with four new `v9*` day-stamp fields added.
