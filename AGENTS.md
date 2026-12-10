# AGENTS.md

Rules for coding agents working in this monorepo of tech demos.

## Scope

- Only add or update files inside `apps/<slug>/` for the demo you were assigned.
- Do not touch other apps.
- Never create new repositories. Every demo lives in this repo.
- Never edit `tracking/` unless you are explicitly told to.

## App setup

- Each app is self-contained and runs on Bun.
- Before any install, create a `bunfig.toml` at the app root with:

  ```toml
  [install]
  minimumReleaseAge = 259200
  ```

- Start from the official scaffold with `bunx create-*` (for example `create-next-app`, `create-vite`, `create-tanstack`).
- Use shadcn/ui with the minimal preset for UI.

## Planning

- Plan with `skills/project-planning/SKILL.md`.
- Write `apps/<slug>/PLAN.md` before writing any code.

## Deliverables per demo

- A short pt-BR `README.md` in the app saying what was tested and what was learned, with a gif or screenshot.
- Open exactly one PR per demo.
- Attach at least one screenshot AND at least one video of the running app to the PR.
