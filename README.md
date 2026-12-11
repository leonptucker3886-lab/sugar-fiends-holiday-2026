# Mushroom Pop — a LeonLink forest puzzler

A single-file link-3 browser game from LeonLink (Kentucky), starring
**Mushroom**, one good pit bull.

The slugs rolled in after the rain and munched the glow right out of
**Cap Hollow**. Then Mushroom dug up the last popping caps. Link them,
pop the spores, and bring the forest lights back.

**Play:** https://sugar-fiends-holiday-2026.vercel.app
(the game was renamed from Sugar Fiends on 2026-12-11; the address stays
the same so old links and saves keep working — it is the canonical URL)

## How to play

1. Drag across **3 or more** touching caps of the same kind to link them —
   corners count.
2. Each link spends one move — links of **7 or more** cost nothing.
3. Clear every goal cap before your moves run out. Stuck? Wait a few
   seconds and Mushroom will point with his nose.
4. Fill the spore meter, then hit **Mushroom Pop** and tap a tile to pop
   a whole 3×3 patch.
5. Link **6+** to grow a **Spore Bomb** that blows up its neighbours —
   link **9+** for a rainbow **Wild Cap** that joins any link. Golden
   **+1** caps refund a move.
6. **Frosted caps** can't link. Clear a cap next to one to thaw it.
   Chain goal links back-to-back to build a **Spore Rush** multiplier.
7. From Level 13, **Puffballs** (✿) pop their four neighbours in a cross,
   chaining into bombs and other puffballs.

**18 levels**, a seeded **Daily Challenge** with streaks, **Mushroom's
Cap Album** (one new mushroom species for every level cleared, spares
from Daily wins and Endless rounds), stars that unlock board themes
(Firefly Grove, Golden Cap), best scores, particles, haptics, sound you
can mute, and progress saved in your browser. Phone-first, no install
needed (installable PWA if you want it), no real money.

Clear Level 12 to unlock **Endless Mode** (∞): round after round of
growing goals, widening cap types, shrinking moves and creeping frost —
frosted, golden, Spore Bomb, Wild Cap and Puffball twists all in play —
with your score piling up until the spores run out. Best endless score
and furthest round are saved, and the game-over screen shares your run.
Saves from the Sugar Fiends days carry straight over, Endless included.

Still glowing afterward? Step into
[Afterglow](https://leonlink.net/lobby/), LeonLink's neon casino lobby —
free Glow, no real money, all shine.

## Tech

One `index.html` — no build step, no dependencies. Painted watercolor
hero art (Mushroom in Cap Hollow), inline SVG caps, WebAudio sound
effects and a gentle music-box loop, localStorage saves, PWA
(`manifest.webmanifest`, `sw.js`, `icon.svg`) with install/update pill.
Deployed on Vercel from this repo's `main` branch. Glow unchanged:
+25 per level, +10 per endless round, signed-out play mints nothing.

## 2026-12-11 Mushroom Pop rename + expansion

Leon renamed Sugar Fiends to **Mushroom Pop** and asked to keep
expanding and decorate accordingly: new painted hero of Mushroom in a
glowing mushroom forest, six mushroom-cap tile types, spore/firefly
drift, mushroom-forest skyline, cap/spore lore throughout (Spore Bombs,
Wild Caps, frosted caps, Spore Rush, the Mushroom Pop blast), Levels
13–18 with the new Puffball cross-pop mechanic, Mushroom's Cap Album
collecting, Daily gains a puffball + album cap, Endless gains puffballs
from Round 3. Save keys, Glow wiring and the canonical URL are
unchanged; anyone who had cleared Level 12 keeps Endless and walks
straight into Level 13.
