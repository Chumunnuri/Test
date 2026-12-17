# Graphics notes (for the next art pass)

Everything is drawn in `index.html` with a canvas. There are no image files: sprites are ASCII maps that are shaded when the game loads. The only binary assets are the fonts in `fonts/`. Line numbers are approximate; search for the names.

## Where things live

| What | Where in `index.html` |
|---|---|
| UI styles (wood/parchment panels, shop buttons, ▲ research badge `.buy .ub`, tooltip) | `<style>` at the top |
| HUD icons (upgrade icons, coin) | `ICONS`, `upgImg`, `unitImg`, `pixImg` |
| Material colour ramps (4 shades each) | `RAMP` |
| Fixed colours (outline `k`, eyes, highlights) | `FIXED` |
| Unit sprites (one ASCII map per unit, `rows` + 2 walk frames in `legs`) | `SPR` |
| Sprite shading (outline, light from upper left) | `shade(rows, color, flip, white)` |
| Team-colour slots `T`/`U` in sprites | `teamRamp` (used by `shade`) |
| Halo around bought/strategic units | `rim()` and `halo` in `buildAtlas()` |
| Per-team sprite atlas (2 facings x 2 frames + hit flash) | `buildAtlas()` |
| Castles and guard towers | `buildCastles()` |
| Island, sea, roads, plaza, forests (built once into a canvas) | `buildTerrain()` |
| Plaza rock outcrops (6 cached 2-layer boulder & ruin clusters) | `buildRocks()`, `rockArt`, `rockOrder`, interleaved in `draw()` |
| HP bars, outlined text | `pbar()`, `label()` |
| Main frame: terrain, units sorted by y, projectiles, fx | `draw()` |
| Projectiles (per-unit distinct arrows, bolts, ice shards, lightning orbs, cannon/turret shots) | `draw()`, comment "projectiles: distinct per-unit pixel arrows" |
| Storm (telegraph ring, "!", cloud, rain, bolts) | `stormZone`, `stormCloud`, `stormWarnRing`, `stormWarnBang`, `drawStorm` |
| Frost witch field, ice block & stun stars | `drawFrost`, `drawIceBlock`, stun loop in `draw()` |
| Cleric heal beam, shield bearer aura, thorns, skeleton summon | `drawHeal`, `drawKnightAura`, `drawThorn`, `drawRaise` |
| Catapult warning ring, tumbling boulder, landing burst & fire pit | `cataWarnRing`, `cataBoulder`, `firePitScorch`, `fireFlame`, `drawFirePit`, `"cataboom"` |
| Blacksmith shield & forge/shatter fx, chain lightning, charge dust/impact, lance thrust & shock charge | `drawShield`, `"forge"`, `"shieldpop"`, `drawChain`, `"dust"`, `"chargehit"`, `drawThrust` (`"thrust"`), `drawShock` (`"shock"`) |

World scale: one art pixel = `P` (2) world pixels. Always snap to `P` and keep `imageSmoothingEnabled = false`.

## Art pass completed (Dec 17 — replaced Dec 16-17 placeholders)

- **Native-scale sprites (`SPR_SC = {}`) & dark forged iron (`RAMP.M`)**: removed the non-integer `SPR_SC` scaling on `cav` (1.15×) and `dia` (1.35×) by authoring both sprites natively at their final pixel size so every unit shares one crisp `P` pixel grid with zero mixels. Added `RAMP.M` (dark forged iron) for sledgehammers, siege ironwork, wheel tires, and skeletal iron armour.
- **Knight / cavalry** (`SPR.cav`, 46×23 body + 6-row gallop legs, native 1×): redrawn as an unmistakable charging warhorse & heavy knight — flowing dark tail, chestnut hindquarters & arched neck (`RAMP.H`), steel chamfron & bridle, draped team caparison (`T`) with gold trim (`g`), rider in plumed great helm with kite shield (`U` + gold cross), and a long horizontal couched lance with a gleaming steel tip and fluttering swallowtail team pennant. Two true 4-leg gallop frames (extended stride vs gathered stride, near legs `H` + far legs `h` + `k` hooves). Charge dust (`"dust"`) upgraded to directional 3-tone dust puffs + kicked-up turf; charge impact now uses dedicated fx kind `"chargehit"` (ink-backed white-gold cross flash, directional forward shockwave arc, and radiating metallic/team sparks).
- **Catapult** (`SPR.dia`, 38×24 body + 6-row spoked wheel legs, native 1×): redrawn as a heavy siege mangonel with reinforced A-frame, leather bumper, rope torsion drum & iron ratchet winch, iron-strapped throwing cup holding a faceted boulder, heraldic team sideboards (`U` + gold diamond + iron bands), and 2 large spoked iron-rimmed wheels that rotate (`+` / `×`) between walk frames.
  - **Lobbed stones (`shells`)**: altitude-scaled ground shadow, parabolic dust/fire trail, and cached 4-frame tumbling pixel boulder (`cataBoulder`, with molten cracks & flame crown when fire-pit research is unlocked).
  - **Impact warning**: cached pixel-snapped dashed crimson ring with gold cardinal ticks and Bayer-dithered fill (`cataWarnRing`), Bresenham closing target ring, and center crosshair.
  - **Landing burst (`"cataboom"`)**: billowing multi-puff dust/fire crater burst, expanding shockwave ring, and arcing rock/earth debris chunks.
  - **Fire pit (`drawFirePit`, fx kind `"firepit"`)**: cached craggy scorched crater with glowing ember cracks (`firePitScorch`), 14 layered animated pixel flame sprites (2 sizes × 4 frames via `fireFlame`), and rising embers.
- **Blacksmith** (`SPR.smith`, 20×16 body + 2-row boots): upgraded to a stout, broad-shouldered forge master with team cap + steel browband, bushy gold-clasped beard, steel pauldrons, riveted leather apron with iron belt, iron-shod boots, and a massive forged iron sledgehammer (`M`/`m`).
- **Skeleton archer** (`SPR.skelA`, 14×11 body + 2-row legs) & **Skeleton shield bearer** (`SPR.skelS`, 14×11 body + 2-row legs): redrawn to share `SPR.skel`'s bone-white ivory skull (`BkBkB`), exposed ribcage, and bony legs while reading clearly by role — `skelA` has a tattered team hood, back quiver, recurved bow (`w`/`q`), and nocked steel-tipped arrow; `skelS` wears a battered iron skullcap, raises a short blade behind, and carries a tall iron-rimmed team heater shield (`U`/`M`/`m`).
- **Blacksmith shield (`drawShield`), `"forge"` & `"shieldpop"`**: `drawShield` now draws a sleek 4-arc cyan-steel barrier ring with 2 orbiting faceted ward diamonds and a sweeping white glint (clean in both close-ups and dense armies); `"forge"` adds an anvil-strike cross flash at the smith, 6 arcing ink-backed molten embers, and a cyan quench ring on arrival; `"shieldpop"` bursts into a cyan flash ring + 10 tumbling ink-backed glass-steel shards.
- **Chain lightning** (`drawChain`, fx kind `"chain"`): upgraded to 3-pass `spellPal` rendering (dark ink shadow -> team electric aura + crackling side-forks -> unbroken pure white core) plus flickering spark bursts at every jumped target node.
- **Frost witch ice block (`drawIceBlock`) & stun marker**: `drawIceBlock` upgraded to a beveled crystalline pixel monolith with dark-ice outline, translucent ice body, diagonal glassy sheen streaks, snowy foot crust, and pulsing facet glints. Stun marker (`u.stunT > time`) upgraded to 3 orbiting ink-backed 4-point gold/frost pixel stars with trailing sparkles.
- **Sniper aim line** (in `draw()`, comment "sniper aiming"): ink-backed dashed pixel sightline that tightens and brightens toward lock-on, paired with a converging 4-corner pixel lock-on reticle around the target.
- **Distinct projectiles** (in `draw()`, comment "projectiles: distinct per-unit pixel arrows"): each shooter (`p.from.type`) now has its own pixel silhouette — living archer (`tri`) wood war arrow with steel tip & winged team fletching; skeleton archer (`skelA`) pale bone-shaft arrow with spectral-green & team wisp; sniper (`snipe`) steel piercing bolt with white/team wind tracer; storm mage (`star`) crackling team lightning orb; frost witch (`hex`) faceted ice shard; guard tower/castle turret banded stone-bolt; blood-mode castle cannon flaming dark-iron cannonball.
- **Removed (Dec 17):** the weakening-arrow debuff pips (`vulnPip`/`drawVuln`) went with the 약화 화살 research, which is now 속사 (archer attack speed +30%, no visual).
- **Tracking storm**: no new art. The storm's fx object follows its field (`f.fx.x/y` are updated in `update()`).
- **Rename**: the old 기사 (`sq`) is now shown as 방패병; its sprite is unchanged.
- **Knight lance thrust (`drawThrust`, fx kind `"thrust"`) & shock charge (`drawShock`, fx kind `"shock"`)**:
  - `"thrust"` (0.2 s) draws a straight pixel-snapped piercing lance streak along `(dx, dy)` up to `len` — ink-outlined silhouette with thin team-colour edging, flared steel lancehead, pure-white spine/pointed tip, early tip glint, needle sparks, and 3 staggered parallel speed lines that narrow and fade cleanly (clearly distinct from the berserker's curved `"cleave"`).
  - `"shock"` (0.4 s, "충격 돌격") draws an expanding ink-backed Bresenham shockwave ring in team colour reaching `r` (60), radiating connected cracked-earth ground fissures, inner tremor dashes, central slam flash, arcing dust/earth clods, and 6 bursting ink-backed yellow pixel stun stars.
- **Corpse blast**: reuses the `"pop"` fx in the team colour with radius `BLAST_R`.
- **Plaza rock outcrops (`buildRocks()`, `rockArt`, `rockOrder`)**: replaced the 6 placeholder grey circles on `OBST` (`r = 24` world px = `12` art px) with 6 distinct seeded 3/4-view pixel-art clusters of weathered granite boulders and broken carved ruin stones (twin boulders, broken ashlar pillar stub, stepped granite shelf, fallen ruin lintel, tiered cairn, split cleft boulders). Each outcrop is pre-rendered once at `1 px` per art pixel (`P = 2`, `46×46` art px) into two cached canvases:
  - **`base`** (drawn after `terrain`, under ground spells and units): heightfield-projected Bayer-dithered cast shadow to the lower-right, radiating flagstone cracks, and scattered lit/shaded perimeter pebbles.
  - **`upper`** (interleaved into the y-sorted `vis` unit pass at `sortY = o.y` via pre-sorted `rockOrder`): orthographic 3/4 Z-buffered rock faces lit from the upper-left with 4×4 Bayer dithering, darker vertical front cliffs, ashlar masonry seams on ruin blocks, inter-stone crevice separation, restrained moss accents & base grass tufts, and a crisp 1-px `INK` (`#1d1626`) outline. Footprint tightly matches the `r = 24` collision circle while rising peaks occlude units walking behind and units in front draw over the shaded lower faces; projectiles and catapult stones fly over them.

## Ideas left open

- The berserker's wider cleave (research) reuses the same `"cleave"` fx with a bigger `r`.
- **Knight size & charge (Dec 17):** `cav` body radius 18 → 21 (drawn natively at 1×, `SPR_SC = {}`); the charge tramples anything within `CHARGE_REACH` (10) of the horse's body.
- **Charge lane (Dec 17):** no visual on purpose (user asked); enemies are simply kept out of the strip (`lanes`).
