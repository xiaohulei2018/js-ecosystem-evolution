# Agent Instructions

This repo is a hands-on learning timeline for the JavaScript ecosystem. Follow the roadmap in `README.md` and preserve the historical progression from browser-only JavaScript to modern full-stack tooling.

## Core Principles

- Keep each phase folder independently runnable.
- Add a short `README.md` inside each phase folder.
- Explain what problem each phase solves compared with the previous phase.
- Add beginner-friendly explanation docs when a phase introduces concepts that a new learner may not yet know.
- Keep examples small, focused, and educational.
- Prefer clarity over production polish.
- Do not introduce tools, frameworks, or abstractions before the phase where they belong.

## Phase Boundaries

- Early browser phases should use plain HTML, CSS, and JavaScript.
- Do not use npm before the Node/npm phase.
- Do not use bundlers before the build tooling phase.
- Do not use React before the React phases.
- Do not use TypeScript before the TypeScript phase.
- Do not use Next.js before the final modern full-stack phase.

## Folder Expectations

Each phase folder should include:

- runnable source files
- a phase-level `README.md`
- an optional `EXPLANATION.md` for beginner-oriented concept walkthroughs
- a clear learning goal
- a short explanation of the pain point that motivated the next ecosystem step

When useful, include a minimal `package.json` with scripts such as `dev`, `start`, or `test`, but only after the roadmap has introduced Node/npm.

## Beginner Explanations

Use `EXPLANATION.md` inside a phase folder when the runnable example introduces foundational ideas that deserve slower explanation. This is especially useful for early phases where the learner may not yet know HTML structure, CSS selectors, browser APIs, JavaScript variables/functions, modules, npm, build tooling, React concepts, backend APIs, authentication, TypeScript, or full-stack framework conventions.

Keep the runnable files small and readable. Prefer putting longer teaching material in `EXPLANATION.md` instead of filling source files with large comment blocks.

Good explanation docs should:

- explain the exact files in that phase, not generic theory detached from the example
- define new vocabulary before using it heavily
- connect syntax to the visible behavior of the app
- explain why the current approach exists historically
- explain what pain or limitation motivates the next phase
- avoid introducing future tools as solutions before the roadmap reaches them

## Commit Style

Prefer small commits that correspond to one learning phase or one focused documentation update.
