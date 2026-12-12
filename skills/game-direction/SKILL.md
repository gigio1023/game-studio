---
name: game-direction
description: >
  Use to explore original game ideas from taste, audit a pitch or a partial
  prototype, or decide what to test before continuing or pivoting. Use
  game-production for an approved milestone and game-review for a build
  verdict. Project files alone do not request a direction audit.
---

# Game Direction

Identify the choice the creator faces and the smallest interaction that
could inform it. The creator owns concept selection, changes of direction,
stage advancement and public promises. An audit leaves files untouched.

## Existing direction

For an accepted pitch or partial prototype (`direction-carry-in`), preserve
the fixed constraints. Separate observed play, reported behavior and the
unproven experience. Name **one action, its visible consequence and the
question to observe** in the first playable build. Keep existing choices
unless the creator explicitly reopens them. Leave implementation to a
separate request.

For example, a quiet room puzzle already lets the player turn a dial.
Keep the one-room limit. On the first turn, one exit closes and another
opens. Does the player notice the new route without a prompt? A note that
the puzzle feels mysterious leaves this question open.

If the direction is unclear (`brownfield-unknown`), inspect the notes and
prototype for prior decisions and their owner. Ask only about a conflict
that would change the proposed play check. Use
`references/direction-review.md` for a deeper audit.

## New ideas

Only when exploring new concepts (`taste-to-game`), use
`references/taste-to-game.md`. Start with remembered moments, desired
feelings and hard limits. Compare a few original concepts by what the
player actually does and how the world responds. Changing the setting
alone does not create another interaction. Recommend at most one and
leave selection open. Use `references/creator-interview.md` when the
creator wants a longer conversation.

For an optional scope comparison in a Game Studio checkout, consult
`research/game-knowledge/references/cases/README.md`. Carry over the
source's limitations and explain which constraints differ.

## Handoff

Answer routine questions directly. Reserve the full record and status code
for a requested handoff. Include only decisions the creator has made.

```text
Entry mode:
Direction source:
Authority owner:
Concept status:
Creative brief or candidate brief:
First playable build:
Safe assumptions made:
Human decision needed:
Next step:
```

For that record, use `UNROUTED`, `TASTE_DISCOVERY`, `CONCEPT_SLATE`,
`CREATIVE_BRIEF`, `FIRST_BUILD_PLANNED`, `DIRECTION_LOCKED` or `PARKED`.
Only explicit acceptance of the direction permits `DIRECTION_LOCKED`.
