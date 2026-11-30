# 🎙️ STUDIO PACK — 84 MUSIC ENHANCEMENTS (v3.7, 2026-11-30)

Why the music sounded like noise: every monster played the same 8 notes every bar, all at once, all at the same volume, in a wall of sound. My Singing Monsters works because **each monster sings one composed part of a song** — parts interlock, take turns, and breathe. This pack rebuilds the music on exactly that model: 32-step composed parts per monster (a full 4-bar phrase over the C–Am–F–G loop), studio voices, a harmony engine that makes clashes impossible, song form (build → chorus → answer bar), a real mix, and the 8 seasonal tunes recomposed for the new engine.

## A. Studio voices — a composed part + a rebuilt voice for every monster (1–24)
1. **Bass part** — composed 4-bar line: roots anchor, fifths lift, octave pops in bar 3.
2. **Bass voice** — sine + triangle blend through a lowpass sweep, placed dead-center, zero reverb (clean bottom).
3. **Drums part** — the kit pattern is now read as kick/snare/hat roles per column with bar-aware variation.
4. **Drums voice** — rebuilt kit (see §B), centered and dry so the groove stays punchy.
5. **Pluck part** — a sunny 4-bar pentatonic riff with stepwise motion, not random columns.
6. **Pluck voice** — short staccato square through a brightness-capped filter, panned left.
7. **Arp part** — chord-tone pattern that changes shape every bar and resolves in bar 4.
8. **Arp voice** — soft sine sparkle, panned right, octave shimmer only on chosen steps.
9. **Pad part** — voicings follow the chord loop with a swell shaped per bar.
10. **Pad voice** — detuned saw pair with slow attack, wide-left, washed in space reverb.
11. **Shaker part** — accent pattern with ghost ticks, locked to the groove's offbeats.
12. **Shaker voice** — two-layer band-passed noise (tick + wash), panned right, near-dry.
13. **Bells part** — chord-tone chimes placed as answers, never on top of the lead.
14. **Bells voice** — FM bell with a longer, cleaner decay, panned right, generous space send.
15. **Lead part** — the singer: a real 4-bar melody with a question (bars 1–2) and an answer that resolves home (bar 4).
16. **Lead voice** — vibrato triangle with a soft sub-octave shadow, near-center, present but never harsh.
17. **Marimba part** — bouncy 4-bar counter-melody that fills the lead's gaps.
18. **Marimba voice** — woody sine + harmonic ping, short and round, panned left-of-center.
19. **Flute part** — long chord-tone lines that float over bars 2–4.
20. **Flute voice** — breathy vibrato sine with legato joins, panned far-left, airy reverb.
21. **Brass part** — stab answers in the F and G bars, silent while the lead sings.
22. **Brass voice** — filtered saw stack with a slower bloom, panned right, no shrill top.
23. **Harp part** — glissando runs that climb in bar 1 and cascade home in bar 4.
24. **Harp voice** — clear sine plinks with a high shimmer, panned far-right, the wettest voice in the band.

## B. Drum kit & percussion craft (25–30)
25. **Kick** — added a click transient on top of the pitch-drop body so it reads on small speakers.
26. **Snare** — noise crack plus a tuned 190 Hz body with a tighter envelope.
27. **Hats** — closed ticks on offbeats, an open hat lifts the end of each bar.
28. **Shaker layering** — tick + wash layers so it sounds shaken, not sprayed.
29. **Percussion accents** — downbeats hit harder, offbeats lighter (a real velocity map).
30. **Turnaround fill** — bar 4, last two steps: a little drum fill leads back to the top.

## C. Harmony intelligence (31–40)
31. **Chord-tone targeting** — arp, bells, flute and brass always land on tones of the bar's chord.
32. **Cadence resolution** — melodic parts resolve to tonic chord tones at the end of bar 4.
33. **Bass movement** — root → fifth → octave composed per bar, with a next-chord pickup into each new bar.
34. **Register separation** — every voice owns an octave lane; parts can't pile into the same register.
35. **Doubling control** — the arp's octave doubling now appears only as occasional sparkle, not on every note.
36. **Passing tones** — lead and marimba parts move stepwise between chord tones, like real melodies.
37. **Call & response** — the lead sings bars 2–3; brass and bells answer in bar 4.
38. **Pad voicing** — color tones (3rd/5th) voiced above the root so chords feel warm, not muddy.
39. **Suspension color** — bar-3 parts lean on extensions (9ths/6ths) that resolve in bar 4.
40. **Key safety net** — every pitch the engine can produce is snapped to the C-major pentatonic scale or the current chord. Nothing can clash, whoever is tapping.

## D. Groove & humanization (41–48)
41. **Micro-timing** — ±5 ms deterministic timing offsets per step: human feel, zero drift.
42. **Velocity humanization** — ±15% per-note variation so repeated notes don't sound stamped out.
43. **Accent map** — bar starts strongest, mid-bar medium, offbeats light.
44. **Per-tune swing** — seasonal tunes set the swing engine to fit their feel (hoedown shuffles, truck lilts).
45. **Legato joins** — flute and pad notes overlap a breath into the next step.
46. **Staccato shaping** — pluck and marimba stay short and detached.
47. **Tail cleanup** — every envelope lands before the same voice's next hit; no pile-up mud.
48. **Ghost notes** — quiet in-between ticks from shaker/hats on the busy tunes.

## E. Mix & master (49–58)
49. **Gain staging** — a documented level for every voice; the lead sits on top, the pad underneath.
50. **Stereo pan map** — 12 fixed positions spread across the field; bass and drums stay centered.
51. **Studio bus** — all voices route through one bus with gentle soft-clip saturation (warmth + glue).
52. **Space send** — a second generated-impulse reverb used as a send, dosed per instrument.
53. **Dry low end** — bass and kick get no reverb send, keeping the bottom end clean.
54. **Brightness ceilings** — per-voice lowpass caps so square/saw voices never turn harsh.
55. **Auto-ducking** — when 5+ voices land on one step, melodic velocities trim automatically. No more wall of noise.
56. **Fade-in** — the studio bus fades in when the band starts.
57. **Tune-change dip** — switching tunes dips and lifts the bus instead of cutting harshly.
58. **Level guard** — the mix is analyser-verified: audible and full, with peaks kept safely under clipping.

## F. Song form & arrangement (59–68)
59. **Bar roles** — bar 1 is groove-only (bass, drums, pad, pluck, marimba, arp, shaker); the singers rest.
60. **Chorus lift** — bars 2–3 open up: lead, flute and harp enter.
61. **Answer bar** — bar 4: the lead rests, brass and bells answer, the fill plays.
62. **First-loop build** — pick a tune and loop 1 plays groove-crew only; the full band lands in loop 2.
63. **Audition honesty** — bar roles and form never mute tap-a-monster auditions, row previews or cell taps.
64. **Density by composition** — recomposed tunes keep ≤5 voices on any step.
65. **Freeze-Chord aware** — parts follow the frozen chord when Freeze is on.
66. **High-Key aware** — the new engine applies the transpose toggle to every voice.
67. **Copy-the-Beat safe** — the challenge, row previews and grid all run unchanged on the new voice engine.
68. **Everywhere the music plays** — hub groove, Song of the Day and saved Songs all run on the new engine.

## G. Seasonal tunes, recomposed for the new engine (69–76)
69. **🌸 Blossom Bounce** — sparser, brighter: marimba carries it, bells only on the turns.
70. **🌧️ April Rain** — pad + harp rain with long flute lines; half the notes, twice the calm.
71. **🏖️ Beach Day Jam** — brass stabs placed as answers, lead phrases in the gaps, groove drives.
72. **🍦 Ice Cream Truck** — bells as the truck chime with room to ring; swing lilt on.
73. **🍂 Harvest Hoedown** — pluck rolls thinned to a real banjo pattern; shuffle swing on.
74. **🎃 Pumpkin Parade** — heartbeat kick + snare, eerie chime answers, long dark spaces.
75. **❄️ Snowflake Waltz** — harp gliss steps on the lilt, chimes sparse, everything floats.
76. **🎄 Jingle Jam** — jingle bells up front but uncluttered; brass punches only on answers.

## H. Stage feedback & feel (77–84)
77. **Sing pulses** — each monster pulses in time with its own actual notes (audio-clock aligned).
78. **Part labels** — every monster wears its job: "sings the melody", "keeps the beat", "adds sparkle"…
79. **Tune captions** — picking a tune shows its tempo, feel and band size.
80. **Note sparkles** — little ♪ glyphs float up from monsters as they sing.
81. **Row glow** — a monster's grid row glows while its part is sounding.
82. **Tempo on the buttons** — season tune buttons show their BPM.
83. **Hub groove, upgraded** — the clubhouse background groove uses the same parts engine.
84. **Songs remember their feel** — saved Song slots now also store tempo and swing, and restore them on play.

## How it was verified
A note-event recorder inside the engine logged every note while each tune played in the running game. Measured per tune: every melodic pitch inside the scale/chord (0 clashes), notes-per-bar in a musical range (never a wall), per-bar variety (parts genuinely change across the 4 bars), bar-role silence where the form says rest, max simultaneous voices per step, and analyser levels (full but never clipping). Full regression + fit suites pass unchanged.
