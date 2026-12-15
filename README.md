# Agent Skills by alastbing (draft, not published)

Two skills distilled from real, repeated workflows — not written from theory.

| Skill | What it does | Born from |
|---|---|---|
| `mirror-consistency-check` | Verifies a mirrored/migrated page or dashboard against a source inventory, in the rendered output, before anyone may claim "consistent" | A nine-chart dashboard mirror that reported "aligned" while six charts weren't rendering and axes had been silently changed |
| `x-post-verification` | Claim-by-claim verification of viral social posts with a four-grade verdict, concept-swap detection, undisclosed-link and conflict-of-interest audit | Repeated hot-post checks where a real quote was welded to a sales pitch |

## Install (once published)

```bash
npx skills add alastbing/agent-skills
```

Or copy either skill folder into your agent's skills directory. Each skill is
a single `SKILL.md` — no code, no dependencies.

## Proposed repo layout

```
agent-skills/
├── README.md
├── mirror-consistency-check/SKILL.md
└── x-post-verification/SKILL.md
```

One repo, two skills: stars concentrate instead of splitting, and the repo
can grow skill by skill (macro-data monitoring and chart annotation are
next candidates).
