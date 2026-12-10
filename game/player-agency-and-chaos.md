---
status: developing
canon: false
---

# Player Agency, Branching and Chaos

This document records the current high-level interactive design direction. It does not define a final rules engine. Treat numeric examples and unconfirmed mechanics as proposals only.

## Player perspective

Kristina is the protagonist. The player primarily chooses Kristina's actions, dialogue and decisions.

A scene may temporarily place the player in control of another character when the narrative is specifically focused on that character. The opening road-diversion sequence is the established example: the player makes decisions for Nadia because the immediate scene follows her. This does not change who the protagonist is.

Characters retain their own personalities, knowledge, motivations and agency. A temporary perspective shift must be narratively motivated, not arbitrary character switching.

## Meaningful choices

Choices should change something that matters. Depending on the scene, a choice may affect:
- what the player learns or notices;
- who trusts, likes, doubts or misunderstands a character;
- which route, scene, encounter or piece of evidence becomes available;
- what another character does independently;
- what consequences arrive immediately or later;
- which optional scenes, secrets, achievements or endings can be reached.

Do not present cosmetic dialogue variations as major branching choices. Branches may reconverge when appropriate, but a choice should still have a meaningful effect on the route or experience. Some choices, such as the HOME SAFE route, genuinely end or bypass the main adventure.

## Character agency and HellNet

HellNet is an interactive, two-way communication channel between Kristina and Nadia, not merely an exposition feed.

Either woman can initiate messages, reply, share discoveries, ask questions, send warnings, maps, memes, teasing or completely unnecessary commentary. Their messages can influence what the other does. For example, Kristina may trust a discovery, ignore it, ask Nadia to investigate further, or encourage an idea that makes everything worse.

Nadia's information can be useful without always being reliable. Kristina should not simply receive updates while Nadia drives the plot. Both women have independent agency and both can stir up trouble. Neither is permanently the sensible one.

HellNet can carry practical information and emotional texture at the same time: clues, warnings, jokes, thirsting after handsome men, "GIRL", and the kind of chatter that makes their friendship feel alive. Crowley secretly monitors the channel for security reasons and also notices Nadia's comments about how handsome he is. He is vain enough to enjoy the compliments and will occasionally tease her while pretending he did not read them.

## Chaos tracking

The current design direction is to track three related values:
- **Kristina Chaos** — the consequences of Kristina's own choices.
- **Nadia Chaos** — the consequences of Nadia's own choices and independent actions.
- **Twisted Sisters Chaos** — the shared impact of their combined mischief.

Individual actions can affect an individual meter, the shared meter, or both. Nadia's off-screen or independent actions may change the state even when the player is making decisions as Kristina. The system should reflect that the two women enable each other and that consequences can be delayed.

High chaos is not a fail state. It may unlock unusual encounters, unexpected discoveries, bonus scenes or alternative routes. Lower chaos may make some people more trusting or grant access to more orderly routes; higher chaos may create restrictions, bans or formal attention while opening other opportunities. Neither path should be treated as the one correct way to play.

### Illustrative scale only

A possible ten-point shared scale has been discussed:
- 0–2: suspiciously responsible.
- 3–4: ordinary adventuring.
- 5–6: minor incidents; Crowley starts noticing.
- 7–8: significant collateral; Bobby documents it.
- 9: emergency meetings and lost shoes.
- 10: **UNLICENSED MENACE EVENT**.

These labels and thresholds are examples, not approved final rules. Do not implement them as fixed mechanics until the scale, scoring and consequences are agreed.

## Stats and rolls

Character stats and dice rolls are core mechanics. Rolls may:
- determine the outcome of an uncertain action;
- reveal information;
- create complications;
- unlock opportunities or alternate routes.

A failed roll should not automatically halt the story. Where appropriate, failure creates another choice, consequence or route. A successful roll may reveal hidden information or an opportunity that would otherwise remain unavailable.

The opening road-diversion beat uses an initial turn-around check, an Intellect check when Nadia investigates after the first failure, and a conditional second turn-around check after a successful investigation.

Rolls use a d20; the rules and numbers agreed so far are in [Dice Rolls](mechanics/dice-rolls.md). The full stat list, other modifiers and failure bands are not yet defined. Do not invent these values or retroactively imply they have been agreed.

## Design principles

- Preserve player agency without requiring every choice to create a completely separate chapter.
- Let characters act independently; the world should not freeze while the player is elsewhere.
- Track consequences consistently across story beats, secrets and incident reports.
- Make hidden routes and achievements have explicit, testable unlock conditions.
- Do not use a secret flag, stat threshold, roll modifier or probability that has not been agreed.
- Keep narrative prose in `story/`, mechanics in `game/`, and secrets/achievements in `secrets/`.
