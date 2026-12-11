# Theory Vault

A personal Obsidian knowledge graph for EECS, mathematics, and theoretical studies.

## Goal
Build a durable, interconnected reference of core theory optimized for **active understanding and long-term retention**—not passive lecture notes. Every note should distill a concept to its intuition, formal statement, dependencies, derivations, and failure modes.

---

## Architecture (Flat Structure)
Instead of deep course or semester folder trees, the vault uses 5 technical folders so concepts can belong to multiple domains at once:

- **`00_Inbox/`** — Quick capture and temporary scratchpad (default folder for new notes).
- **`10_MOCs/`** — **Maps of Content**: curated hubs for enduring, textbook-level disciplines (e.g., *Linear Algebra*, *Probability Theory*, *Signals and Systems*) rather than university course titles. Each MOC includes a manual narrative outline and an automatic Dataview index.
- **`20_Atoms/`** — Atomic concept notes stored flat. One reusable idea per file; navigate via `Ctrl+O` (Quick Switcher), MOCs, and `[[wikilinks]]`.
- **`30_Assets/`** — Images, diagrams, and `.excalidraw` drawings.
- **`99_Meta/`** — Templates, cheatsheets, [[Atom_Types]], and vault documentation.

---

## Taxonomy & Graph View
Every atom is tagged with a single `type` property (see [[Atom_Types]] for full definitions) and a `domain` list pointing to one or more MOCs:

| `type` | Role | Graph Color |
| :--- | :--- | :--- |
| `moc` | Domain hub / map | Magenta |
| `definition` | Quantities, concepts, notation | Azure Blue |
| `law` | Fundamental laws, axioms, empirical relations | Crimson Red |
| `theorem` | Derived results (require derivation/proof) | Gold |
| `model` | Components, devices, architectures, topologies | Cyan |
| `method` | Procedures, analysis techniques, algorithms | Green |
| `phenomenon` | System-level effects & physical mechanisms | Tangerine |

Graph View filters out meta/tooling folders (`-path:copilot -path:99_Meta`) so only actual knowledge nodes appear.

---

## How I Develop the Vault

1. **Create & map:** Add a new atom directly in `20_Atoms/` (Templater auto-applies `Atom_Theory.md`), set `type` and `domain`, and link it under the appropriate topic cluster in its MOC.
2. **Active encoding (written by me):** Study the source, close it, and write the atom in my own words:
   - *Feynman Intuition (ELIF)*
   - *Formal Statement* (canonical equation + SI units where relevant)
   - *Graph Dependencies* — always fill in **Prerequisites**; leave reverse links to Obsidian Backlinks unless it's a flagship consequence
   - *Derivation / Proof Sketch* — include for `theorem`s (and meaningful dimensional/unit derivations); delete empty sections on pure `definition`s/`law`s and renumber headings (`Ctrl+Shift+X`)
   - *Traps & Edge Cases* — written by me for me, capturing assumptions that break and mistakes you want to avoid
1. **Active Recall (`#flashcards/<domain>`):** Spaced Repetition automatically builds subject decks from `#flashcards/<domain>` tags using `Question :: Answer` cards. Cards focus on assumptions, edge cases, and mechanisms—not trivial recall.
2. **AI collaboration rule:** AI acts as a **reviewer and examiner**, never a ghostwriter. Core notes and traps are written by me; AI reviews drafts for blind spots and drafts Active Recall flashcards once it's asked.
3. **Review & sync:** Review due flashcards in Spaced Repetition, flip `status: draft` → `complete` when solid, and sync to GitHub (`Ctrl+Shift+S`).

---

## Key Tooling
- **Templater** — Auto-applies `Atom_Theory.md` in `20_Atoms/` and `MOC_Template.md` in `10_MOCs/`.
- **LaTeX Suite + Extended MathJax** — Fast math snippets backed by `preamble.sty`.
- **Dataview** — Auto-populates the Concept Index table in every MOC.
- **Spaced Repetition** — Deck-based flashcard review directly from atoms.
- **Excalidraw** — Diagrams stored automatically in `30_Assets/`.
- **Obsidian Git** — Version control and cross-device sync.
