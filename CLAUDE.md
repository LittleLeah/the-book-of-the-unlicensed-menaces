# Working with this repository

This repository is the source of truth for **The Book of the Unlicensed Menaces**.

## Context-loading order

1. Read `CANON.md` first. It contains the authoritative high-level canon and its approval rule.
2. Read `world/cosmology.md` when working on realms, nano-realms, Interdimensional Space, cross-reality connections, or the dragon-road mystery. Read the relevant files under `world/` before writing or changing anything involving a character, realm, creature, place, organisation, or piece of lore.
3. For Book One story work, read `story/book-one/outline.md`, `story/book-one/story-architecture.md`, and the relevant chapter/beat files. The architecture document records current direction and guardrails; its open questions and proposals are not settled canon.
4. For interactive mechanics, read `game/README.md`, `game/player-agency-and-chaos.md`, and any relevant detailed files under `game/`.
5. For secrets, hidden outcomes, achievements, and Easter eggs, read `secrets/README.md` and the relevant entry under `secrets/easter-eggs/`.
6. For journal pages and artefacts, read the relevant files under `journal/`.

Do not assume a conversation summary overrides the repository. If a conversation appears to contradict the repository, flag the discrepancy and ask which version should win.

## Canon and uncertainty

- Treat `CANON.md` as authoritative.
- Facts marked `canon: true` in world files are established details. Keep them consistent.
- Ideas marked `canon: false`, drafts, open questions, and proposals are not established facts.
- Do not silently promote a suggestion, brainstorm, or plausible inference into canon.
- If a detail is unknown, leave it unknown or label it as a proposal. Never fill gaps by inventing certainty.
- Do not change `CANON.md` unless a human has reviewed the exact proposed text and explicitly approved it. A PR alone is not that approval.

## Incident reports (INCs)

- INCs are Hell's official incident notification/report system: they are created and numbered centrally by Hell, not by Bobby.
- INC numbers are global Hell-system identifiers, not a sequence within Bobby's journal. There may be thousands of unrelated INCs between the incidents relevant to the protagonists. Never renumber, close gaps, or imply that the journal contains every incident.
- Bobby's Hunters' Journal is his curated archive of copies of selected official Hell INCs: the incidents relevant to his investigations, the protagonists, or the wider story. Its entries are therefore selective and non-consecutive.
- Each substantial story incident that belongs in this archive must have its own directory under `journal/incident-reports/`, containing the copied official record and any related supporting artefacts.
- Start every new archived copy from `journal/incident-reports/INC-TEMPLATE.md`. Preserve the compact, metadata-first format: journal/archive heading, Hell's original INC number and title, classification line, concise labelled fields, and clearly separated annotations. Do not expand reports into long multi-section narratives.
- The formal incident record and Bobby's personal notes are distinct. The labelled fields and classification are part of Hell's official record; Bobby's handwritten notes are his annotations attached to the copy, not the official report itself. Later annotations by other people must also be clearly separated and attributed where known.
- Keep the incident register in `journal/incident-reports/README.md` up to date with links to the selected reports in Bobby's archive. The register should also link to the template; it is not Hell's master incident register.
- Keep entries quick to scan. Use short factual fields and concise notes; include only relevant operational status fields for the incident, but preserve the template's overall visual pattern.
- Record unknown causes and unresolved details explicitly. Clearly distinguish confirmed facts from possibilities; do not invent answers or turn working theories into established canon.
- Preserve Bobby's first-person voice, dry humour, observations, and uncertainty in his annotations.
- Preserve the original official record when adding later information; never rewrite Bobby's annotations as if they were part of Hell's formal report.
- Archived INCs are part of the journal's in-universe historical record and should be considered when writing later chapters, tracking continuity, consequences, recurring chaos, and character accountability.
- When a later event refers to an earlier incident, consult its archived copy rather than relying on memory or a loose summary.

## Secrets and Easter eggs

- Store secrets, Easter eggs, achievements, and optional endings under `secrets/`, with one Markdown file per distinct entry under `secrets/easter-eggs/`.
- Maintain `secrets/README.md` as the index. Every entry must state its exact unlock conditions, outcome, status, and continuity effects.
- Conditions must be explicit and testable. Do not invent dice systems, target numbers, modifiers, probabilities, hidden flags, or thresholds before they have been agreed.
- A secret ending may genuinely end the story or bypass the main adventure. Do not force every branch back onto the main route unless that reconvergence has been deliberately designed.
- Keep secret outcomes consistent with the story and game-design files. A choice that prevents an event must also prevent the downstream incidents, alerts, and character encounters that depend on that event.

## Core creative constraints

- Kristina is the protagonist. Nadia is her companion and co-conspirator, not the main character.
- The Twisted Sisters' friendship is the emotional heart of the story.
- Kristina and Nadia arrive in Hell as ordinary mortal women. Neither has a secret magical lineage, pre-existing powers, prophecy, or assigned destiny.
- Their eventual roles are earned through choices, relationships, and what they build.
- The story is an expanding interconnected universe, designed for meaningful choices, branching routes, and eventual game adaptation.
- Both women have agency. Neither is permanently assigned the sensible role or the chaotic role.
- Preserve established character boundaries and relationships in the relevant character files.

## Naming and continuity

Use the English name **Pancake** consistently. The character's original rescue/background details are recorded in `world/creatures/pancake.md`.

Keep realms distinct from locations and biomes. In particular, The Quietus is a realm; the Blood Ocean is a biome within it; `Iron Lung` is the game setting associated with that realm.
