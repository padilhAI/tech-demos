---
name: project-planning
description: Opinionated MVP-first planning for Bun + shadcn demos. Produces a goal, MVP boundary, task list, stack and deferred items.
---

# Project planning (MVP-first, Bun + shadcn)

## Principles

1. **Goal in one sentence.** State what the single user gets out of the demo, plus a clear single-user MVP boundary: what is in, what is out.
2. **Vertical slices.** Decompose the work into outcome-oriented vertical slices. Each slice is a thin end-to-end path the user can try (UI → logic → result), not a horizontal layer.
3. **Prefer prebuilt libraries.** Use an existing library or component instead of building it.
4. **Official scaffolds.** Scaffold with `bunx create-*` (`create-next-app`, `create-vite`, `create-tanstack`, ...).
5. **Dependency hygiene.** Before any install, add a `bunfig.toml` at the app root:
   ```toml
   [install]
   minimumReleaseAge = 259200
   ```
6. **One opinionated framework.** Pick one and stick to it. For one-screen utilities, skip a framework.
7. **shadcn/ui minimalist.** Init with `bunx shadcn@latest init` using the minimalist preset. Add components only on demand.
8. **Organize by feature.** Group code by feature, not by technical type.
9. **Tests only for critical logic.** No tests for trivial UI or glue.
10. **Light git hooks.** Hooks only for formatting and fast checks.

## Output (write to `apps/<slug>/PLAN.md`)

- **Goal:** one sentence.
- **MVP + outs:** what the MVP includes and what is explicitly excluded.
- **Task list:** ordered vertical slices, each with a verifiable outcome.
- **Stack:** each choice with a one-line rationale.
- **Deferred:** ideas saved for later, outside the MVP.
