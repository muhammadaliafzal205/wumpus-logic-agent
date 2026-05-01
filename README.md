# ⬡ Wumpus Logic Agent

A web-based **Knowledge-Based Agent** that navigates a Wumpus World-style grid using **Propositional Logic** and **Resolution Refutation** to deduce safe cells before every move. Built as a single-file vanilla JS application with a deep-sea terminal aesthetic — no frameworks, no build step, no dependencies.

---

## 🔗 Links

| Resource | URL |
|---|---|
| 🌐 Live Demo | [wumpus-logic-agent.vercel.app](https://wumpus-logic-agent.vercel.app) |
| 📁 GitHub Repo | [github.com/YOUR_USERNAME/wumpus-logic-agent](https://github.com/YOUR_USERNAME/wumpus-logic-agent) |
| 💼 LinkedIn Post | [linkedin.com/posts/YOUR_POST](https://linkedin.com/posts/YOUR_POST) |

---

## 📖 Overview

The agent operates in a randomly generated N×M grid containing hidden **Pits** and a **Wumpus**. It has zero prior knowledge of hazard locations — it must **sense**, **reason**, and **navigate** using a live Propositional Logic Knowledge Base (KB). Before entering any unvisited cell, the agent runs a full **Resolution Refutation** proof to confirm the cell is safe.

---

## ✨ Features

- **Dynamic Grid Sizing** — Configure any grid from 3×3 up to 8×8
- **Random Hazard Placement** — Pits and Wumpus placed randomly each episode; configurable pit density (10%–40%)
- **Propositional Logic KB** — Agent maintains a CNF clause database that grows as it explores
- **Full Biconditional Encoding** — Both directions of `B ⟺ P1 ∨ P2 ∨ ...` encoded in CNF on every visit
- **Resolution Refutation Engine** — Proves `¬P_{r,c} ∧ ¬W_{r,c}` via contradiction before each move
- **Real-Time Metrics Dashboard** — Tracks inference steps, KB clause count, cells visited/proven safe
- **Full Grid Visualization** — Color-coded cells with agent position, percept indicators, and hazard reveals
- **Step / Auto-Run Modes** — Advance one move at a time or watch the agent run automatically

---

## 🌍 Environment Specification

### Percepts

| Condition | Percept |
|---|---|
| Adjacent to a Pit | 💨 Breeze |
| Adjacent to the Wumpus | 🟣 Stench |
| On the Gold cell | ✨ Glitter |

The agent starts at cell `(0,0)`, which is guaranteed safe. Axioms `¬P_0_0`, `¬W_0_0`, and `S_0_0` are added to the KB at initialization.

### Grid Cell States

| Color | Meaning |
|---|---|
| 🟡 Amber border (pulsing) | Agent's current position 🤖 |
| 🟢 Teal glow | Proven safe, not yet visited |
| 🔵 Dark teal | Visited and safe |
| ⬛ Deep navy | Unknown / unvisited |
| 🔴 Coral | Confirmed Pit ⚫ |
| 🟣 Purple | Confirmed Wumpus 👾 |
| ✨ Gold glow | Gold location 💎 |

Hazards are **only revealed** when the episode ends (agent dies or wins).

---

## ⚙️ Algorithm — How It Works

### 1. TELL — Knowledge Base Update

Each time the agent visits cell `(r,c)`, three facts are told first:

```
¬P_{r,c}   — no pit here (agent is alive)
¬W_{r,c}   — no wumpus here (agent is alive)
S_{r,c}    — cell is safe
```

Then the full biconditional is encoded for **Breeze** and **Stench**:

**When Breeze = true** at `(r,c)`:
```
[B_{r,c}]                              — sensor is active
[¬B_{r,c} ∨ P_adj1 ∨ P_adj2 ∨ ...]   — forward: B → hazard exists
[¬P_adji ∨ B_{r,c}]  (for each adj)   — backward: hazard → B
```

**When Breeze = false** at `(r,c)`:
```
[¬B_{r,c}]        — sensor is inactive
[¬P_adj1]         — no pit adjacent
[¬P_adj2]         — no pit adjacent
...
```

The same encoding is applied for **Stench** and **Wumpus** literals.

### 2. ASK — Resolution Refutation

Before moving to any unvisited cell `(r,c)`, the agent proves it is safe:

```
Goal: prove ¬P_{r,c}  AND  ¬W_{r,c}

Method (per literal):
  1. Negate the goal → add [P_{r,c}] as hypothesis to a KB copy
  2. Apply pairwise Resolution on all clause pairs
  3. If empty clause ∅ derived → CONTRADICTION → goal PROVED
  4. Repeat for ¬W_{r,c}
  5. Only move if BOTH proofs succeed
```

Each query is capped at **500 resolution steps** to prevent infinite loops on undecidable queries.

### 3. Navigation Strategy

```
1. Check current cell for Gold (Glitter percept → episode won)
2. Run Resolution Refutation for each unvisited adjacent cell
3. Move to the first cell proven safe
4. If no adjacent safe cell found → scan all globally proven-safe unvisited cells
5. If no safe frontier remains → report STUCK
```

---

## 📊 Metrics Dashboard

| Metric | Description |
|---|---|
| Total Inference Steps | Cumulative resolution steps across all ASK queries |
| Agent Moves | Number of cells the agent has moved to |
| KB Clauses | Current number of CNF clauses in the Knowledge Base |
| Cells Visited | Cells the agent has physically entered |
| Cells Proven Safe | Cells formally proved safe via resolution |
| Agent Position | Current `(row, col)` coordinates |
| Episode Status | `ACTIVE` / `DEAD` / `WON` / `STUCK` |

---

## 🚀 Usage

1. Open `public/index.html` in any modern browser — no build step required
2. Set **Grid Rows**, **Grid Cols**, and **Pit Density** in the left panel
3. Click **Initialize World** to generate a new episode
4. Use **Step Agent** to advance one move at a time
5. Use **Auto Run** to let the agent run at 600ms intervals
6. Watch the KB Log and Resolution Steps panels for live reasoning output
7. Click **Reset** to configure and start a new episode

---

## 📁 File Structure

```
wumpus-logic-agent/
├── public/
│   └── index.html      — Single-file application (HTML + CSS + JS)
├── vercel.json         — Vercel deployment configuration
└── README.md           — This document
```

---

## 🔧 Technical Notes

### CNF Encoding
All KB facts are stored as arrays of literals (disjunctive clauses). The full KB is their conjunction. Both the forward (`B → hazard`) and backward (`hazard → B`) directions are encoded, giving the resolution engine complete information.

### Resolution Engine
- **Tautology filtering** — resolvents containing both `P` and `¬P` are discarded
- **Deduplication** — clause keys are canonicalized and stored in a `Set` to prevent redundant entries
- **Resolution cap** — each ASK query capped at 500 attempts to prevent loops
- **Visited-cell axioms** — `¬P_{r,c}` and `¬W_{r,c}` added on every move, anchoring the proof chain

### Naming Convention
All JavaScript identifiers use `snake_case` (no camelCase). Example: `make_lit`, `resolution_refutation`, `Wumpus_Agent`, `get_adjacent_cells`.

### No Dependencies
Pure Vanilla JS — no frameworks, no libraries. Fonts loaded from Google Fonts (`Orbitron`, `Share Tech Mono`).

### Grid Orientation
Row `0` is displayed at the bottom of the grid (Wumpus World convention). `(0,0)` is bottom-left.

---

## 📝 Example Run (4×4 grid)

```
AXIOM: TELL [¬P_0_0]
AXIOM: TELL [¬W_0_0]
AXIOM: TELL [S_0_0]
PERCEPT at (0,0): Breeze=false, Stench=false
TELL [¬B_0_0]   — sensor inactive
TELL [¬P_1_0]   — no breeze → pit-free
TELL [¬P_0_1]   — no breeze → pit-free
TELL [¬ST_0_0]  — sensor inactive
TELL [¬W_1_0]   — no stench → wumpus-free
TELL [¬W_0_1]   — no stench → wumpus-free

ASK: Is (1,0) safe?
  QUERY: PROVE ¬P_1_0
  NEGATED HYPOTHESIS ADDED: [P_1_0]
  RESOLVE on P_1_0: [P_1_0] ⊕ [¬P_1_0] → [∅]
  → CONTRADICTION FOUND after 1 step
  QUERY: PROVE ¬W_1_0
  → CONTRADICTION FOUND after 1 step
PROVED: (1,0) is safe (2 steps)
MOVE → (1,0)

PERCEPT at (1,0): Breeze=true, Stench=false
TELL [B_1_0]
TELL [¬B_1_0 ∨ P_0_0 ∨ P_2_0 ∨ P_1_1]   — fwd biconditional
TELL [¬P_0_0 ∨ B_1_0]                     — bwd biconditional
TELL [¬P_2_0 ∨ B_1_0]                     — bwd biconditional
TELL [¬P_1_1 ∨ B_1_0]                     — bwd biconditional
```

---

## ⚠️ Limitations

- The agent does not implement arrow / Wumpus-killing mechanics
- Pathfinding to a distant safe cell is direct (no A* or BFS) — the agent teleports to any proven-safe unvisited cell when no adjacent safe move exists
- Resolution is complete for propositional logic but may not prove safety in all ambiguous configurations — the agent reports **STUCK** rather than guess

---

## 👤 Author

**Your Name**
Roll No: 23F-XXXX
AI Assignment 6 — National University of Computer & Emerging Sciences, Chiniot-Faisalabad Campus