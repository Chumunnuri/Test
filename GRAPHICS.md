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
| HP bars, outlined text | `pbar()`, `label()` |
| Main frame: terrain, units sorted by y, projectiles, fx | `draw()` |
| Projectiles (arrows/bolts/stones, all share one look) | `draw()`, comment "projectiles: pixel arrows" |
| Storm (telegraph ring, "!", cloud, rain, bolts) | `stormZone`, `stormCloud`, `stormWarnRing`, `stormWarnBang`, `drawStorm` |
| Frost witch field | `drawFrost` |
| Cleric heal beam, knight aura, thorns, skeleton summon | `drawHeal`, `drawKnightAura`, `drawThorn`, `drawRaise` |

World scale: one art pixel = `P` (2) world pixels. Always snap to `P` and keep `imageSmoothingEnabled = false`.

## Added on Dec 16 (placeholder art, worth a proper pass)

- **Skeleton archer** (`SPR.skelA`): copy of the skeleton with a bow (`w`) and arrow (`m`). Raised by the necromancer's "해골 궁수" research, together with a skeleton shield bearer.
- **Skeleton shield bearer** (`SPR.skelS`, Dec 17): the skeleton frame behind a round team shield (`U`) with an iron boss (`m`). Rises in front of each skeleton archer.
- **Removed (Dec 17):** the weakening-arrow debuff pips (`vulnPip`/`drawVuln`) went with the 약화 화살 research, which is now 속사 (archer attack speed +30%, no visual).
- **Chain lightning** (`drawChain`, fx kind `"chain"`): jagged team-coloured line with a white core, drawn through every unit the storm mage's bolt jumps to. Lives 0.3 s.
- **Sniper aim line** (in `draw()`, comment "sniper aiming"): dotted team-colour line from the sniper to its target during the 0.5 s aim. It gets brighter as the shot nears.
- **Tracking storm**: no new art. The storm's fx object follows its field (`f.fx.x/y` are updated in `update()`).
- **Blacksmith** (`SPR.smith`): stocky figure with team cap, beard (`a`), leather apron (`l`) and hammer (`m`/`w`). New this evening.
- **Blacksmith shield** (`drawShield`): ring of ink-outlined blue pixels that slowly turns around a shielded unit. Sparks fly from the smith when it gives one (fx kind `"forge"`) and shards burst when it breaks (fx kind `"shieldpop"`), both in `draw()`'s fx loop.
- **Catapult** (`SPR_SC.dia = 1.35`): drawn 35% bigger than its art. `SPR_SC` scales any sprite. Its stones are `shells`, drawn in `draw()` as a lobbed stone with a ground shadow; the red impact circle with a closing yellow ring is drawn under the units (comment "catapult impact warning").
- **Catapult fire pit** (`drawFirePit`, fx kind `"firepit"`): dark scorched ellipse with flickering pixel flames, drawn on the ground under units. Placeholder, could use a proper flame sprite.
- **Knight / cavalry** (`SPR.cav`, 34x21 art + 4-row gallop legs, horse colour `RAMP.H`): plumed great helm, team tabard and kite shield with a gold cross, couched lance with a team pennant, chestnut horse in a team caparison with gold trim. Redrawn on Dec 16 after the first version looked bad. Charge dust is fx kind `"dust"` in `draw()`.
- **Frost witch research**: growing frost field (the `stasis` fx gets `cur`, the share of its full radius shown; `drawFrost` clips to it), stun marker (3 yellow pixels circling above the head, in `draw()`), ice block (`drawIceBlock`, a pale-blue crystal box over the unit). All placeholders.
- **Rename**: the old 기사 (`sq`) is now shown as 방패병; its sprite is unchanged.
- **Corpse blast**: reuses the `"pop"` fx in the team colour with radius `BLAST_R`.

## Ideas left open

- Projectiles all look like arrows: storm mage bolts, sniper bolts and skeleton arrows could each get their own look (`p.from.type` tells them apart).
- The berserker's wider cleave (research) reuses the same `"cleave"` fx with a bigger `r`.

- **Knight size (Dec 17):** `cav` body radius 18 → 21 and sprite drawn at 1.15× via `SPR_SC.cav`; the charge tramples anything within `CHARGE_REACH` (10) of the horse's body.
- **Charge lane (Dec 17):** `drawLanes()` draws the knight's charge strip (team light colour, ink dashed edges) on the ground layer while enemies are kept out of it (`lanes`, `LANE_HOLD` 1 s after the charge ends).
