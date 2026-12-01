# Universal Master Context — Master Spec

This is the master spec for universal-master-context, the Master Context
generator repo. It says what this repo must be and what the generator must
do. The seed template it started from lives in repoverse-master; this file
is the universal-master-context version of it, filled in from the repo's
own docs.

## What this repo is

- One repo, one project, one job: write one lightweight Master Context
  file, contoured to the project. A repo that does two jobs gets split.
- A kit, public and MIT, and anyone can use it. See `LICENSE`.

## What the kit is

- A lightweight generator that writes a contoured CONTEXT.md — under 150
  lines — for any project, so an AI agent starts with the right context
  and nothing extra.
- Who it is for: anyone handing a project to an AI agent that needs to
  start with the right context, not a full repo dump.
- The contours: `templates/` holds five — code, creative canon, business
  ops, multi-agent, and the CRTA master toolkit.
- The skill: `skills/universal-master-context/SKILL.md` (6,753 bytes,
  98 lines). Trigger: "Use when a project needs one context file."
- The live generator: `preview/index.html` — pick a contour and a
  hardware tier, copy your CONTEXT.md.
- The handoff schema: `schemas/handoff.json`. Hardware profiles:
  `examples/hardware-profiles.md`.

## What it does, and what it does NOT do

- Writes one CONTEXT.md, contoured to the project type, the hardware
  profile, and progressive disclosure. Every generated file stays between
  60 and 120 lines, hard ceiling 150.
- It never copies file contents inline. It points to schemas, specs, and
  skills with relative links instead.
- It does not write the project. It writes the context the agent starts
  from.

## The standard files

This repo carries the standard files from the master: the README, the
agent contract, the license, the ignore list, the env example, the
changelog, the handoff, the mistakes log, the llms map, the contributing
guide, the package file, the manifest, the why, the feather standard, the
security note, the code of conduct, the verify script, the new-repo script,
the start-here spec, the example, the agent-etiquette skill, the repo-audit
skill, the skill-use skill, the likeness-gate skill, the nation model, the
routes map, the smoke test, the pull request template, the issue template,
and the CI workflow. The check is `node tests/smoke.test.mjs`. It must pass.

## The master rules

- Propose first, build only after explicit approval. An information
  request is never build approval. Show the exact wording first, wait for
  the yes, then build.
- One bit at a time. Build one piece, test it, report it, then move on.
- Define first. No layout, no app, no feature is built without a brief
  first: the feature list, the style guide, one job per screen, and the
  states per screen. The brief is approved in exact words before any
  builder is sent.
- Never silently change a brand colour. A fix that would change a colour,
  a token, or a brand value is reported first, and a human decides.
- No private data in public repos. No keys, no passwords, no databases,
  no uploads, no .env files. Ever.
- Product code stays private unless the owner says public.
- Verify before reporting. Never claim a task is complete from the build
  alone. Check it with a direct tool result, a file read, an exit code, or
  a test pass. If it cannot be verified, say so plainly.
- Rule of 2. A failing command, build, or edit gets at most 2 retries
  with the same error. Then halt, report the exact error, and wait.
- Every repo carries ROUTES.md, the map of how the repos work together.
- Every repo records skill use in HANDOFF.md under "Skills used", one
  line per skill per use.
- NATION.md is the motherboard. Every new repo gets a layer and a
  position in it before it is built.

## The budgets (Feather Standard)

- A code file stays under 20 KB.
- A skill stays under 8 KB, plain, zero dependencies. The
  universal-master-context skill is 6,753 bytes.
- A theme file stays under 8 KB.
- A kit engine stays under 6 KB.
- A single theme's CSS stays under 400 bytes.
- Contrast: text at 4.5:1 for AA and 7:1 for AAA, muted text at 4.5:1 for
  AA. Measure text against the surface it sits on, and take the worst case.
- Measured Dec 1, 2026: this repo is 124,737 bytes in total. The smoke
  test checks the per-file budgets, not the total.
- Every generated CONTEXT.md stays between 60 and 120 lines, hard ceiling
  150. The skill itself is 98 lines.

## A per-project spec

The project spec is `docs/START_HERE.md`. It is still a blank template
— filling it in is still open. The five contour templates in `templates/`
are the working spec for what a generated CONTEXT.md holds. The project
spec is approved in exact words before anything is built from it. A spec
that is only a draft is marked draft, and nothing is built from a draft.

## Skills

- A skill is one job, written plain, under 8 KB, with zero dependencies.
- Shared skills live in the master, in `skills/`. A new repo from the
  master gets them all. The shared skills are agent-etiquette, repo-audit,
  skill-use, and likeness-gate. This repo carries all four, plus its own
  `universal-master-context` skill.
- Per-project skills live in the project repo, in `skills/`, named for the
  job they do. A skill that belongs to one project never goes in the master.
- A skill never names the owner. It says "the owner approves", never a
  person's name. A buyer becomes the owner of their own copy.
- Registry: `universal-master-context` is listed in repoverse-master's
  `SKILL_REGISTRY.md` under its own section, trigger "Use when a project
  needs one context file." — the same words as the skill file.

## Before a launch or a sale

- The repo is audited with the repo-audit skill. The audit measures every
  claim a second time from the raw files. No claim ships without a
  measurement behind it.
- The copy is checked with the owner's likeness gate before it ships.
- The offer is checked with the positioning and empathy skills before it
  is sold.
- Nothing brand-affecting ships unseen. The owner approves the exact
  wording first.
