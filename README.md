# GCS City Stat Tracker HUD

A compact, draggable HUD for **Gate City Shadows** (Denver 2082) that shows:
- Campaign date (auto-2082 or manual),
- Weather (text),
- Temperature (°F),
- Border Heat for **FTZ / UCAS / Sioux / PCC / Aztlan**,
- **Current Job** (GM-editable line for your active run).

Compatible with **Foundry VTT v13**. Designed for the **shadowrun6-eden** system.

---

## Requirements

- Foundry VTT: v13 (tested on latest v13 build)
- Game System: `shadowrun6-eden`

---

## Installation

1. **Manual**
   - Copy the `gcs-city-hud` folder into your Foundry `Data/modules/` directory.
   - Ensure your `module.json` contains:
     - `"esmodules": ["scripts/gcs-city-hud.js"]`
     - `"styles": ["styles/gcs-city-hud.css"]`
     - `"languages": [{ "lang": "en", "name": "English", "path": "lang/en.json" }]`

2. **Enable**
   - Launch your world → *Manage Modules* → enable **GCS City Stat Tracker HUD**.

> Tip: If you update files and don’t see changes, bump the version in `module.json` (e.g., `0.5.0 → 0.5.1`) and reload the VTT to bust cache.

---

## Usage

- The HUD appears as a small **framed window**. Drag the **window header** to move it.
- Position is saved **per client** (each user can park it where they like).
- GM-only header menu (kebab) includes:
  - **Edit HUD** (toggle),
  - **Reset Position**,
  - **Clear Job**.

### GM Editing

Click **Edit** (inline chip) or **Edit HUD** (header menu) to open the edit bar:

- **Date Mode**: `auto` (uses today’s month/day but year 2082) or `manual` (enter a date).
- **Weather**: `Sun / Clouds / Rain / Snow / Lightning` (shown as text).
- **Temperature (°F)**: use the ± stepper.
- **Border Heat**: while in edit mode, click the **pips** under each faction to set 0–5.
- **Current Job**: type any short label (e.g., *Dead Drop on Colfax*).
- Click **Save** to broadcast updates to players immediately.

---

## Macro / API

A small API is exposed under the module:

```js
const api = game.modules.get("gcs-city-hud").api;

// Read or patch world state
api.get();                                // -> { dateMode, dateManual, weather, tempF, heat: {...}, jobName }
api.set({ weather: "rain", tempF: 63 });  // merge patch

// Current Job helpers
api.setJob("Dead Drop on Colfax");
api.clearJob();

// Position (client)
api.getPos();                              // -> { top, left }
api.setPos({ top: 140, left: 12 });

// UI
api.openConfig();                          // open in edit mode
api.render();                              // re-render the HUD
