# Sugar Fiends — Seasonal Holidays 2026

A single-file holiday link-3 browser game from LeonLink (Kentucky).

The slugs froze every light on **Mount Boom** and made off with the holiday
treats. Link the sweets, charge your fiends, and bring the season back before
the New Year. Yes, they are vibrating. It is the sugar. Probably.

**Play:** https://sugar-fiends-holiday-2026.vercel.app
(old address https://meth-fiends-holiday-2026.vercel.app still works)

## How to play

1. Drag across **3 or more** touching treats of the same kind to link them —
   corners count.
2. Each link spends one move — links of **7 or more** cost nothing.
3. Clear every goal treat before your moves run out. Stuck? Wait a few
   seconds and the fiends will point at a link.
4. Fill the frost meter, then hit **Winter Blast** and tap a tile to shatter
   a 3×3 patch.
5. Link **6+** to forge a **Sugar Bomb** that blows up its neighbours —
   link **9+** for a rainbow **Wild Star** that joins any link. Golden
   **+1** treats refund a move.
6. **Frozen treats** can't link. Clear a treat next to one to thaw it.
   Chain goal links back-to-back to build a **Sugar Rush** score multiplier.

12 levels with frozen/golden twists, a seeded **Daily Challenge** with
streaks, stars that unlock board themes, best scores, particles, haptics,
sound you can mute, and progress saved in your browser. Phone-first, no
install, no real money.

Clear Level 12 to unlock **Endless Mode** (∞): round after round of growing
goals, widening treat types, shrinking moves and creeping frost — frozen,
golden, Sugar Bomb and Wild Star twists all in play — with your score piling
up until the sugar runs out. Best endless score and furthest round are saved,
and the game-over screen shares your run.

Still glowing afterward? Step into
[Afterglow](https://leonlink.net/lobby/), LeonLink's neon casino lobby —
free Glow, no real money, all shine.

## Tech

One `index.html` — no build step, no dependencies. Inline SVG treats and
fiends, WebAudio sound effects, localStorage saves. Deployed on Vercel from
this repo's `main` branch.

A fan-made holiday puzzler. Not affiliated with Seriously.

## 2026-12-11 LeonLink overhaul

Night-square / parchment / one-gold restyle with painted watercolor hero
art, LEONLINK presents intro (tap to skip), compact HUD, rules that unfold,
finger-down (pointerdown) controls, full keyboard play (arrows + Space +
Enter), landscape/square layouts, installable PWA (`manifest.webmanifest`,
`sw.js`, `icon.svg`) with install/update pill hidden once installed, and a
gentle music-box loop. Glow unchanged: +25 per level, +10 per endless
round, signed-out play mints nothing. A Playgama Bridge build is derived
from this file separately (not in this repo).
