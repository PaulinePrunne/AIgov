# AI Governance Mapping — Project Spec
*Handoff document for Claude Code. Read this before touching any file.*

---

## What this is

A dynamic, interactive mapping tool for AI governance actors. Built as a static site (HTML + JSON), hosted on GitHub Pages or Netlify. The owner (Prune) scores actors across dimensions, exports the data, and pushes to update the live site. Visitors see a read-only view of the scored table.

The tool is built for analytical and research purposes — political economy of AI governance. Think of it as an interactive, scored version of a stakeholder power/interest matrix, but multi-dimensional and with a rich actor hierarchy.

---

## File structure

```
/
├── index.html       — the entire app (single file, no build step)
├── data.json        — all data: actors, scores, scenarios, initiatives
└── SPEC.md          — this file
```

No dependencies, no npm, no build process. Open `index.html` directly or serve from any static host.

---

## Data architecture (`data.json`)

### Top-level keys

| Key | Purpose |
|---|---|
| `meta` | Version info |
| `dimensions` | The three scoring dimensions and their subcategories |
| `actorCategories` | All actors, grouped by category |
| `groups` | Tags for filtering (Frontier AI, Middle powers, etc.) |
| `initiatives` | Policy frameworks and diplomatic initiatives |
| `scenarios` | Named scenario presets |
| `currentScenario` | ID of the active scenario |

### Dimensions

Three top-level dimensions, each with subcategories. Scores live at the subcategory level. Category score = simple average of subcategory scores (may add weighting later).

```
Agency / Power
  ├── Innovation
  ├── Regulation
  ├── Competition
  ├── Capital
  └── Reputation

Risk Exposure
  ├── Democratic systems
  ├── Labour markets
  ├── Loss of control
  ├── Catastrophic risk
  └── Reputational

Benefit Potential
  ├── Economic windfall
  ├── Control / Power
  ├── Welfare
  └── Power consolidation
```

### Actor hierarchy

```
actorCategories[]
  └── actors[]
        ├── id, label, type, groups[], description
        ├── initiatives[]       — IDs of linked initiatives
        ├── scores{}            — { subcatId: 1-5 }
        └── subActors[]
              ├── id, label, description
              ├── initiatives[]
              └── scores{}
```

Countries have subActors (e.g. US → NIST, Government, Military). Private sector, supranational, and general public actors are flat (no subActors) for now.

**Country score = average of subActor scores** (when subActors have scores). If no subActor scores, falls back to direct actor scores.

### Groups (for filtering)

Tags applied to actors. A country can belong to multiple groups.
- `frontier_ai` — Frontier AI powers
- `middle_powers` — Middle powers
- `middle_income` — Middle income countries (placeholder)
- `global_south` — Global South (placeholder)
- `ai_model_companies` — AI model companies

### Initiatives

Both policy frameworks and diplomatic initiatives live in the same array. Differentiated by `type`:
- `policy_framework` — binding or non-binding policy
- `diplomatic_initiative` — summit, network, multilateral process

Each initiative has:
- `strength`: `strong` | `moderate` | `weak`
- `geographic_reach`: `global` | `regional` | `national` | `subnational`
- `status`: `active` | `proposed` | `draft` | `completed`
- `score_modifiers{}` — **reserved for v2** — will hold delta scores per actor/subcat
- `actors[]` — IDs of all connected actors and subActors

### Scenarios

A scenario is a named context with a set of active initiatives. Switching scenario will (in v2) apply initiative score modifiers on top of baseline scores.

```json
{
  "id": "baseline_2025",
  "label": "Baseline 2025",
  "description": "...",
  "activeInitiatives": ["eu_ai_act", "nist_rmf", ...],
  "isDefault": true
}
```

---

## Scoring

- All scores are integers 1–5
- 0 = unscored (displayed as —)
- Scores are stored in `actor.scores` or `subActor.scores` as `{ subcatId: value }`
- Category averages are computed at render time, not stored
- **Weighting system is deferred to v2** — all subcategories currently equal weight

---

## Features built in v1

- [x] Collapsible actor rows (country → subActors)
- [x] Score cells — click to open picker (0–5), colour-coded
- [x] Hover tooltips on score cells
- [x] Actor side panel — description, groups, scores, initiatives, subActors
- [x] Initiative side panel — details, connected actors, strength/reach
- [x] Initiative badges on actor rows (policy = purple, diplomatic = green)
- [x] Scenario switcher (tab bar)
- [x] Add scenario (name + description)
- [x] Group filter chips
- [x] Export JSON (downloads data.json)
- [x] Import JSON (paste + parse)
- [x] localStorage autosave
- [x] Status bar

---

## Deferred features (v2+)

### Initiative modifier system
Each initiative will carry `score_modifiers` — delta values applied to actor scores when the initiative is active in the current scenario. The displayed score = baseline + sum of active modifiers. A "Show baseline" toggle strips modifiers. This requires a rethink of score storage: baseline scores vs computed scores.

### Policy cards
Each initiative gets a full card view with its own scored dimensions:
- Ambition (1–5)
- Enforceability (1–5)
- Geographic reach (1–5)
- Speed of implementation (1–5)
These are NOT visible in the main matrix — only in the initiative's side panel.

### Comparison tool
Select 2+ actors → side-by-side score comparison across all dimensions. Probably a modal or new tab.

### Charts / visualisations
The data structure already supports these. Planned views:
- Scatter plot: any two dimensions as axes, actors as dots, colour by category/group
- Radar/spider chart: full actor profile across all dimensions (for actor cards)
- Bubble chart: two axes + bubble size = third dimension
- Scenario comparison: same actor across all scenarios on a radar

### Network / relationship graph
Actors as nodes, shared initiatives as edges. Filter by initiative type, geography, scenario. Deferred until core tool is stable.

### Weighting system
Per-dimension or per-subcategory weight multipliers. Stored in `dimensions[].weight` and `subcategories[].weight`. Currently all = 1.

### Cell descriptions
Per-cell text notes explaining how a specific dimension score was assigned for a specific actor. Store in `actor.cellNotes[subcatId]`.

### Other countries
Currently: US, China, EU, UK, France. More to be added. Same structure: `subActors` with Government, Military, Agencies + country-specific bodies.

---

## Design decisions to preserve

1. **Dark theme only** — intentional, not a bug
2. **Sticky actor column** — left column stays visible on horizontal scroll
3. **Sticky table header** — top rows stay visible on vertical scroll
4. **Score 0 = unscored** — never display 0, always display — 
5. **Badges**: purple = policy framework, green = diplomatic initiative
6. **Country score = average of subActors** when subActors are scored, direct otherwise

---

## How to add actors

Add to `data.json` under the correct `actorCategories` entry. Use this template:

```json
{
  "id": "india",
  "label": "India",
  "type": "country",
  "groups": ["middle_powers", "middle_income"],
  "description": "...",
  "initiatives": [],
  "subActors": [
    {
      "id": "india_government",
      "label": "Government",
      "description": "...",
      "initiatives": [],
      "scores": {}
    }
  ],
  "scores": {}
}
```

## How to add initiatives

Add to `data.json` under `initiatives[]`:

```json
{
  "id": "my_initiative",
  "label": "Initiative Name",
  "type": "policy_framework",
  "status": "active",
  "year": 2025,
  "actors": ["actor_id_1", "actor_id_2"],
  "description": "...",
  "strength": "moderate",
  "geographic_reach": "global",
  "score_modifiers": {}
}
```

Then add the initiative ID to each relevant actor's `initiatives[]` array.

---

## Owner workflow

1. Open the live site in browser
2. Click a score cell → pick 1–5
3. localStorage autosaves as you go
4. When done: click Export JSON → save as `data.json` in repo → push to GitHub
5. Alternative: edit `data.json` directly on github.com (pencil icon) — paste exported content

---

*Last updated: 2025. Maintained by Prune (Pauline Weil).*
