# Contributing

Contributions are welcome. Keep the skill modular, readable, and easy for creators to use.

## Principles

- Do not put project-specific scripts, storyboards, or assets into the skill core.
- Keep `SKILL.md` concise. It should route the workflow and reference modules.
- Put detailed workflow rules in `references/`.
- Put user-facing documentation in `docs/`.
- Put reusable sample projects in `examples/`.
- Put behavior checks in `tests/`.

## Adding a Module

1. Add a focused Markdown file under `references/`.
2. Link it from `SKILL.md` only if it becomes part of the main workflow.
3. Add or update a test case under `tests/`.
4. Update `docs/module-overview.md`.
5. Update `CHANGELOG.md`.

## Editing Prompt Logic

When editing prompt generation rules, make sure:

- Character Lock, World Lock, and Style Lock are injected into prompt bodies.
- Prompt Source Trace only lists details that appear in the prompt body.
- Storyboard continuity state carries into shot cards and prompts.
- QA rules can catch regressions.

## Manual Validation

Run the test cases in `tests/` by asking Codex to use `$ai-director` on each case. A successful run should produce the expected project overview, continuity report, locks, shot cards, prompts, and QA.
