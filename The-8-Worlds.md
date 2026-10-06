# The 8 Jharkhand Regional Worlds

Adhering to Section 6, 7-14, 21, and 35 of the Game Architecture Bible.

<div align="center">
  <img src="https://raw.githubusercontent.com/Ranjeet7680/Super-Mario-Bros/main/assets/diagram-world-map.svg" alt="The 8 Jharkhand Regional Worlds Map" width="100%" />
</div>

<br/>

Every world in *RRR — Jharkhand Quest* is a complete playable level with unique atmospheric parallax shaders, environmental physics mechanics, authentic regional voice cues, and progressive level-to-level progression (`nextLevelBtn` / `LevelRegistry`).

---

### World 1-1: Ranchi Plateau Gateway
* **Visual Atmosphere:** Red soil (*Murram*) trails, Tagore Hill plateau silhouettes, Sal tree canopies, and Sohrai tribal mural line art.
* **Core Vocabulary:** Precision jump timing, Patrol Beetles, Forest Chargers, Brass Lantern Checkpoints.
* **Live Features:** Multi-tiered teaching ledges, spring flower canopy launch, and secret Sohrai Lore Tablet.
* **Soundscape:** Raag Bhupali Bansuri melody with vibrant Dholak rhythm.

---

### World 2-1: Hundru Falls Wilds
* **Visual Atmosphere:** Towering natural Chotanagpur cataract originating from mountain ridges, flanked by rugged basalt canyon gorge cliffs (`#061D18`), multi-tier crashing water sheets, billowing white-cyan mist plumes, and an ethereal 7-color prismatic mist rainbow arc (`rgba(244,67,54)` to `rgba(156,39,176)`).
* **Geology & Platforms:** Wet riverbed basalt granite (`#1C2833`) with surface moisture water sheens, emerald green river moss tufts (`#2E7D32`), animated rushing turquoise rapids channels (`#00E5FF` to `#006064`), and directional flow wave chevrons.
* **Core Vocabulary:** Animated water current platforms with velocity push (`currentSpeed: ±80-110px/s`), vertical spring water lifts, balanced Section 3 moving lifts (`moveRange: 60px`), and rainbow mist secret canopy routes.
* **Assist & Fairness:** Fail-safe assist stone platform spanning the cascade chasm (`x: 1220, y: 515, width: 440`) and throttled respawn loop protection (`isRespawning`).

---

### World 3-1: Netarhat Sunset Hills
* **Visual Atmosphere:** Queen of Chotanagpur crimson/magenta twilight, flying golden wind streak particles, and drifting highland fog.
* **Core Vocabulary:** Directional mountain wind forces (`windForce: 75px/s`) affecting Kabir's horizontal speed, floating cloud timber bridges, and cliff gaps.

---

### World 4-1: Betla Forest Frontier
* **Visual Atmosphere:** Dense Sal & Mahua canopy, deep emerald jungle silhouettes, and ancient Chero dynasty fort stone ruins.
* **Core Vocabulary:** Charger patrol lanes, elevated timber canopies, river Auranga crossing platforms, and fort bastion secrets.

---

### World 5-1: Deoghar Heritage-City
* **Visual Atmosphere:** Sacred Baidyanath temple courtyards, Shivaganga stepped ghats, red cloth festive canopies, and golden dawn ochre skies.
* **Core Vocabulary:** Shikhara ledges, rhythmic floating stone platforms, bell chime sound accents, and Panchshul checkpoint.

---

### World 6-1: Jamshedpur Industrial Run
* **Visual Atmosphere:** Steel foundry skyline, blast furnace chimneys, rising ember sparks, and industrial gantry walkways.
* **Core Vocabulary:** Reversible conveyor belts with animated moving chevrons (`currentSpeed: ±100-120px/s`), high crane girder moving platforms, and Jubilee Park arch.

---

### World 7-1: Dhanbad Coal-Mine Depths
* **Visual Atmosphere:** Subterranean coal shaft adit, timber scaffold supports, darkness with warm safety lamp light pools, and floating coal dust specks.
* **Core Vocabulary:** Minecart rail tracks, collapsing coal shaft ledges, subterranean pit chasms, and mineral gateway exit.

---

### World 8-1: Damodar Storm Summit
* **Visual Atmosphere:** Tempest storm clouds, dynamic periodic lightning flashes illuminating the mountain silhouettes, torrential rain streaks.
* **Core Vocabulary:** Multi-system synthesis (tempest headwind `windForce: 95px/s`, torrential water surges, oscillating cloud platforms), culminating at the Grand Jharkhand Reconnect Torana.

---

## Multi-Level Progression Architecture

```mermaid
flowchart LR
    W1[World 1: Ranchi] -->|Next Level| W2[World 2: Hundru]
    W2 -->|Next Level| W3[World 3: Netarhat]
    W3 -->|Next Level| W4[World 4: Betla]
    W4 -->|Next Level| W5[World 5: Deoghar]
    W5 -->|Next Level| W6[World 6: Jamshedpur]
    W6 -->|Next Level| W7[World 7: Dhanbad]
    W7 -->|Next Level| W8[World 8: Damodar]
    W8 -->|Grand Triumph| W1
```

* **Dynamic Save State:** Cleared regions unlock in `localStorage` (`rrr_unlocked_level`) and become permanently selectable from the Ranchi Camp Level Select Modal.
* **Victory Screen:** Level stats roll-up with Echo Shard count, completion time, and S/A/B rank rating, featuring the pulsing gold `Next Level ▶` action button.

---

## Biome-Specific Platform Geology & Shaders

| Biome | Surface Type | Foundation Texture | Distinctive Environmental Details |
| :--- | :--- | :--- | :--- |
| **World 1: Ranchi** | `ground` | Laterite *Murram* Red Soil (`#8D4024`) | Dark subsoil strata, green grass tufts, hand-painted white *Sohrai* chalk motifs |
| **World 2: Hundru** | `stone` / `water` | Wet Riverbed Basalt (`#1C2833`) & Rapids | Moisture sheen highlights, emerald river moss tufts (`#2E7D32`), turquoise rapids channel |
| **World 3: Netarhat** | `ground` / `wood` | Highland Red Soil & Sal Planks | High wind sway, rotated golden autumn leaves, coniferous pine needle tiers |
| **World 4: Betla** | `ground` / `wood` | Jungle Humus Soil & Heavy Boles | Ancient Palamu Fort stone watchtowers, glowing bioluminescent fireflies |
| **World 5: Deoghar** | `stone` | Sandstone Temple Flagstones (`#D7CCC8`) | Terracotta friezes (`#BF360C`), Shikhara spires, falling marigold petals |
| **World 6: Jamshedpur**| `stone` / `conveyor` | Industrial Steel Plating (`#263238`) | Yellow/black diagonal hazard stripes, rivets, smokestacks, forge embers |
| **World 7: Dhanbad** | `stone` | Anthracite Coal Seam (`#141414`) | Mineral crystal facets (`#78909C`), timber shoring props, pithead wheels |
| **World 8: Damodar** | `stone` / `water` | Tempest Slate Rock & Torrent | Periodic multi-branch lightning strikes, torrential slanted rain streaks & splash rings |

---

## Stability & Freeze Prevention Architecture

1. **Respawn Throttling (`isRespawning`):**
   * **Root Cause:** Pit falls and damage respawns previously fired unthrottled `setTimeout` callbacks inside the 60 FPS `update(dt)` loop, permanently locking player coordinates at spawn (`x: 80, y: 440`).
   * **Fix:** Introduced an atomic `this.isRespawning` mutex flag in `GameApp`. Both pit rescue and lethal damage set the flag immediately, execute a single discrete reset to the active checkpoint, and release the lock after completion.
2. **Dialogue Deadlock Prevention:**
   * **Root Cause:** If dialogue triggered without explicit key up/down edges, `dialogue.isActive` returned early in `update(dt)`, halting physics and level timers.
   * **Fix:** Added global window `click` and `keydown` (`Space`, `Enter`, `Escape`, `KeyE`, `KeyF`) listeners directly inside `DialogueManager`, with array type safety guards and non-empty text validation in `startDialogue()`.
3. **Fair Platform Spacing:**
   * World 2 Section 3 moving platforms tuned from `moveRange: 90px` to `60px` with an assist stone platform positioned across the chasm floor, guaranteeing 100% fair jumps.
