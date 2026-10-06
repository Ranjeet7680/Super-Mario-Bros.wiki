# Complete UI, Animation & Acting Architecture

Blueprint Reference: `RRR_Complete_Game_UI_Animation_Acting_Architecture_20000_FINAL.pdf`

---

## 🌟 Full Player Journey Flow

```mermaid
flowchart TD
    Boot["1. Boot & Logo Reveal\n(3 pulses: Rewind, Reimagine, Reconnect)"] --> Lobby["2. Ranchi Base Camp Lobby\n(Hero Idle + Play Button + Menu Bar)"]
    Lobby --> Select{"Player Action"}
    Select -->|"Play"| Loading["3. Loading Screen & Regional Art\n(Progress Bar + Gameplay Tips)"]
    Select -->|"Level Select"| Map["4. The 8 Worlds Map Grid\n(Unlocks & Badges)"]
    Select -->|"Character"| Viewer["5. Kabir Showcase\n(Outfits & Animation Previews)"]
    Select -->|"Settings"| Config["6. Settings & Accessibility\n(Audio, Contrast, Shake, Text Speed)"]
    Select -->|"Credits"| Credits["7. Production Credits"]
    Map --> Loading
    Loading --> TitleCard["8. Title Card Reveal\n(World 1-1 Objective Whoosh)"]
    TitleCard --> Game["9. Core 2D Platforming\n(Movement, Shards, Beetles, Chargers)"]
    Game --> Goal["10. Torana Gateway Restored"]
    Goal --> Victory["11. Staged Victory Results\n(Rank, Shards, Time, Next Level Button)"]
    Victory -->|"Next Level ▶"| Loading
    Victory -->|"Return to Camp"| Lobby
```

---

## 🌳 Procedural Jharkhand Botanical Architecture (`WorldRenderer.drawDetailedTree`)

Replacing flat geometric shapes with authentic, living botanical rendering of indigenous Jharkhand trees:

| Tree Species | Regional Name | Visual & Anatomical Characteristics |
| :--- | :--- | :--- |
| **Sal Tree** (*Shorea robusta*) | सखुआ / सरहुल (State Tree) | Tall tapered hardwood trunk, root flares, deep bark fissures (`#3E2723` $\rightarrow$ `#6D4C41`), branching forks, and dense multi-lobed lush emerald foliage (`#1B5E20` $\rightarrow$ `#43A047`). |
| **Palas Tree** (*Butea monosperma*) | पलाश ("Flame of the Forest") | Gnarled dark bark, decorated with clusters of fiery vermilion and orange blossoms (`#FF3D00`, `#FF9100`, `#FFEA00`) nestled between the leaves. |
| **Mahua Tree** (*Madhuca longifolia*) | महुआ | Broader spreading umbrella-like canopy with warm golden-olive foliage tones (`#33691E` $\rightarrow$ `#7CB342`). |
| **Highland Pine** | चीड़ (Netarhat Highlands) | Multi-tiered coniferous needle fans (`#0D2B14` $\rightarrow$ `#2E7D32`) with wind deflection. |

### Technical Highlights
1. **Multi-Lobe Organic Canopy:** Each tree is constructed from 9+ overlapping organic foliage lobes with dark shadow bases, mid-tone volumes, scalloped leaf cluster edges, and sunlit crescent highlight rims.
2. **Harmonic Wind Sway:** Leaves, boughs, and blossom clusters sway organically based on `Math.sin(time * 2.2) * windForce`, intensifying dynamically in wind-heavy worlds like Netarhat Hills and Damodar Storm.
3. **Soil-Anchored Placement:** Trees in the world space are anchored directly to the platform surface coordinates, giving realistic depth behind Kabir, enemies, and Echo Shards.

## 📖 Animated Cinematic Story Intro Sequence (`StoryManager.js`)

A 4-Act illustrated narrative sequence introducing the lore of Jharkhand and Kabir's mission, complete with procedural canvas scene animations, typewriter dialogue, and trilingual voice acting:

| Act | Scene Title | Visual Artistry & Motion | Regional Narrative |
| :--- | :--- | :--- | :--- |
| **Act I** | **The Sacred Homeland**<br/>(पवित्र धरती) | Ancient Torana gateway standing tall amidst swaying Sal forests, glowing sunset horizon, and singing birds. | Jharkhand in tranquility, bound by ancestral harmony and sacred torana gateways. |
| **Act II** | **The Cosmic Fracture**<br/>(गूंज का विखंडन) | Dark cosmic rift tearing across the sky, flashing purple fissures, shattering the Torana into scattered glowing Echo Shards. | The Rift of Echoes tears through the land, fragmenting ancient gateways across all 8 regions. |
| **Act III** | **The Elder's Mandate**<br/>(गुरु कृपाला का आदेश) | Guru Kripal by a sacred campfire holding an ancient scroll, glowing wisdom aura, instructing Kabir. | Guru Kripal decrees Kabir's quest to gather the scattered shards and restore balance. |
| **Act IV** | **Kabir's Resolve**<br/>(कबीर का संकल्प) | Kabir standing proudly on Ranchi Plateau with flowing saffron scarf, looking out toward distant highlands. | Kabir sets forth across Ranchi Plateau, Netarhat, Hundru, and beyond to reconnect Jharkhand. |

* **Features:** Typewriter text rendering, full spoken narration in English, Hindi, or Nagpuri via the Speech Synthesis API, responsive controls with keyboard (`Space`/`Enter`/`Escape`) and touch navigation, and persistent intro state in `localStorage`.

---

## 🎮 PlayStation 5 DualSense & Cross-Platform Control System

The game features first-class input abstraction with support for PlayStation 5 DualSense controllers, desktop keyboards, and mobile touchscreens:

```
[ Input Engine ]
       │
       ├─► ⌨️ PC Mode: WASD / Arrow Keys, J / K / L / Space, Shift / C
       ├─► 🎮 PS5 DualSense: Cross (Jump), Square / R1 (Dash), Triangle (Interact), Options (Pause)
       └─► 📱 Mobile Touch: On-screen D-Pad, Jump, Dash, and Interact buttons
```

### PS5 DualSense Button Mapping
| PS5 DualSense Button | Action | In-Game Mechanics |
| :--- | :--- | :--- |
| **Cross (✕)** | Jump / Advance | Variable jump, coyote jump, story/dialogue advance |
| **Square (□) / R1** | Dash | $440\text{px/s}$ invulnerability burst, enemy stomping |
| **Triangle (△)** | Interact / Talk | NPC Elder dialogue, lore tablets, gateway activation |
| **D-Pad / Left Stick** | Move Left / Right | Snappy acceleration with surface friction |
| **D-Pad Down / L2** | Fast Fall | $1900\text{px/s²}$ downward drop |
| **Options Button** | Pause / Settings | Opens Settings & Accessibility Modal |

### Dual-Rumble Haptic Feedback (`Gamepad.vibrationActuator`)
* **Light Pulse ($70-80\text{ms}$):** Common Echo Shard pickup, footsteps.
* **Medium Rumble ($180-250\text{ms}$):** Rare Echo Shard discovery, Checkpoint Lantern ignition, Dash burst.
* **Heavy Impact ($300-400\text{ms}$):** Enemy collision damage, bottom pit rescue.
* **Triumph Pulse ($500\text{ms}$):** Torana Gateway activation and regional victory.

---

## 🌊 Hundru Falls Cascading Water Architecture & Level Geometry

1. **Dynamic Water Cascades:** Replaced static block visuals with multi-layer vertical water plumes featuring canyon fissure crevices, falling water gradients (`rgba(178, 235, 242, 0.85)`), animated flowing streak lines, and billowing mist spray clouds at impact zones.
2. **Granite Riverbed Platforms:** Water-themed platforms rendered with deep granite bedrock foundations, rounded river stones, and rushing crystal rapids along the surface.
3. **Calibrated Assist Geometry:** Fixed offscreen platform clipping across all 8 worlds, repositioning assist ledges to `y: 505` within the native $960 \times 540$ logical canvas view.

---

## 🎭 Character Acting Library (Appendix C)

* **Neutral / Idle:** Balanced posture, natural breathing, looking around every 8–10 seconds.
* **Determined:** Forward gaze, firm stance, scarf fluttering in the breeze.
* **Worried / Danger:** Brows raised inward, reduced motion when approaching traps.
* **Relieved:** Exhale, shoulders drop, small smile upon reaching a Checkpoint Lantern.
* **Celebrating / Victory:** Raised arms, modest smile, upward camera tilt at the Torana Gateway.

