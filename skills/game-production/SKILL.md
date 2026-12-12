---
name: game-production
description: >
  Use to plan an approved game milestone, implement a playable change,
  run an extended build session or check a release schedule. Route concept
  choices to game-direction and independent readiness claims to game-review.
  Skip engine-only maintenance unrelated to a playable goal.
---

# Game Production

Start from the accepted direction. Name the player action, the expected
change, the smallest build that tests it and what to cut if it costs too much.
If the goal depends on a disputed design choice, identify that decision
before committing to a build.

## Scope

- **Plan.** Inspect the project and return the milestone, cut and fallback
  without editing. Use `references/milestone-planning.md` for a roadmap.
- **Implement.** Make requested reversible changes inside the approved scope.
  Launch the relevant build and try the action when possible. Name any
  missing runtime or failed check. Preserve unrelated work.
- **Long run.** Use `references/long-run-control.md`. After two consecutive
  support-only checkpoints, return to a player-facing change or play check.
  If both are blocked, report the concrete obstacle before more support work.

## Implementation route

Inspect the installed engine, version and project conventions first. Pass
the goal, cut and expected play check to the matching implementation tool.
Keep the current stack. If no matching skill is available, use project
tooling and versioned engine documentation.

- **Browser.** Use the matching skill from
  [OpenAI Game Studio](https://github.com/openai/plugins/tree/main/plugins/game-studio/skills)
  when available, for example `phaser-2d-game` for Phaser 2D. Check
  `references/web-playable-build.md` for runtime evidence. For a camera
  following a moving player, inspect the existing scene camera and configured
  physics before budgeting new systems.
- **Godot.** Use `godot-best-practice` when available for the project's
  version. For 3D follow behavior, inspect the active
  [Camera3D](https://docs.godotengine.org/en/stable/classes/class_camera3d.html)
  and the project movement controller. Use `references/godot-playable-build.md` for
  verification and `references/godot-reference-patterns.md` only when
  adapting a demo. Check the license, adaptation and runtime behavior first.

## Release

For a release or update, follow `references/release-ledger.md`. Record the
version players receive, delivery target, observed live version and rollback
target. Check store schedules only for release planning. For Steam Next Fest,
open the [Steamworks event index](https://partner.steamgames.com/doc/marketing/upcoming_events/nextfest)
and the specific page for each edition. Report cancellation status, exact
registration deadline with time zone and separate demo deadlines. If the page
is unavailable, leave the affected dates unverified.

## Progress report

Give the mode, build identifier or planned milestone, player-visible change,
cut or fallback, changed artifacts, observed evidence and next build. Separate
failed, skipped and blocked checks. Mark the active claim `planned`,
`checked`, `failed` or `blocked`. Use `USER_DECISION_NEEDED` for a required
creator choice. A build command alone proves no input response.
Return any scope or stage decision to the creator. Obtain explicit
authorization for publication, uploads, spending, destructive actions and
version-control writes.
