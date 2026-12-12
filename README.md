# Game Studio

Portable agent skills for AI-assisted game development.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/agent%20skills-Claude%20Code%20%7C%20Codex%20%7C%20open%20format-111827)](skills/)

Game Studio provides three [Agent Skills](https://agentskills.io) for
choosing what to test, building a playable milestone and reviewing the
evidence. The [research library](research/game-knowledge/README.md)
is optional. An existing installation of `game-knowledge` can be retired
after checking for local changes. Updating the three skills leaves older
standalone copies in place.

## Skills

| Skill | Use it for |
| --- | --- |
| [`game-direction`](skills/game-direction/SKILL.md) | Compare original ideas or preserve a chosen direction and identify one untested interaction. |
| [`game-production`](skills/game-production/SKILL.md) | Define a playable goal, decide what to cut, use project tooling and record play and release evidence. |
| [`game-review`](skills/game-review/SKILL.md) | Assess each build independently and distinguish a failed check from missing evidence. |

## Install And Update

Install globally with the [skills CLI](https://github.com/vercel-labs/skills) so
the selected skills are available across game repositories:

```bash
npx skills add gigio1023/game-studio --global --skill '*' --agent claude-code codex --yes
npx skills add gigio1023/game-studio --global --skill game-review --agent claude-code codex --yes
```

Refresh the globally installed Game Studio skills with the same CLI:

```bash
npx skills update game-direction game-production game-review --global --yes
```

The CLI detects the current agent or asks which agent to target. Use explicit
`-a` flags when both Claude Code and Codex should share the global install.
Each skill remains self-contained, and distribution uses only `npx skills`.

## How The Skills Think

- **A milestone is a playable build, not a task list.** Plan the smallest
  build that retires the biggest uncertainty; never call a prototype a vertical slice.
- **The human owns taste.** Agents propose, compare, implement, and verify;
  concept selection, Direction Lock, and public promises stay with the
  creator.
- **Mechanical evidence is not a playable build.** Files existing, projects
  loading, and tests passing never stand in for a player performing the action
  and seeing the consequence.
- **Activity is not progress.** Long runs classify material checkpoints as
  playable, evidence, support, or blocked — and support work gets a circuit
  breaker.
- **Context matters.** Use practitioner cases to propose questions, keep
  commercial figures tied to their original samples and verify release
  dates on the official event pages.

See [Philosophy](docs/philosophy.md) for the full principles.

## Repository Map

| Path | Purpose |
| --- | --- |
| `skills/` | Three installable skills with their own operating references. |
| `research/game-knowledge/` | Optional case studies, release notes and source material. |
| `evals/` | Manual fixtures: behavior cases, trigger cases, and the three-way run protocol. |
| `research/foundations/` | Source-backed game-craft syntheses behind the skill references. |
| `docs/` | Philosophy, plain-language glossary, and README assets. |
| `tools/` | Repository validation script for contributors. |

## License

Game Studio is released under the MIT License. See [LICENSE](LICENSE) and
[NOTICE.md](NOTICE.md).
