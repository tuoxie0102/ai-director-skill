# AI Director Skill

AI Director Skill is a reusable Codex skill for AI short-film creation. It turns scripts, story worlds, style references, and user-provided storyboards into a complete AI image and video prompt package.

It is not a simple prompt generator. It works like a director layer:

```text
Project input
-> Story Function Analysis
-> Storyboard Continuity Engine
-> Style Translation
-> Character / World / Style Lock
-> Standard Shot Cards
-> Prompt Generator
-> Image Prompts
-> Video Prompts
-> Prompt QA
-> AI Short-Film Prompt Package
```

## What It Does

- Analyzes the story function of every shot.
- Maintains spatial, action, prop, character, and time continuity across storyboard shots.
- Translates abstract style references into executable visual language.
- Locks character, world, and style consistency before prompt generation.
- Generates standard shot cards from user-provided storyboards.
- Generates Chinese and English image prompts.
- Generates Chinese and English video prompts.
- Injects Character Lock, World Lock, and Style Lock into prompt bodies.
- Adds Prompt Source Trace for auditability.
- Runs Prompt QA to catch continuity, style, and generation risks.

## What It Does Not Do

- It does not automatically create new storyboards.
- It does not manage image assets or project databases.
- It does not edit video.
- It does not replace your Obsidian project files.
- It does not require copying the skill into every project.

## Installation

Copy the skill folder into your Codex skills directory:

```text
C:\Users\<your-user>\.codex\skills\ai-director
```

The installed folder should contain:

```text
ai-director/
  SKILL.md
  agents/
  references/
```

If you keep this repository checked out elsewhere, copy or symlink the `ai-director` project folder into the Codex skills directory according to your local workflow.

## Quick Start

Use a direct invocation:

```text
Use $ai-director. 我要制作一个AI短片。
项目文件在：<你的 Obsidian 项目路径>
请读取剧本、人设、世界观、风格参考和分镜，生成完整《AI短片 Prompt 包》。
```

Or paste your material directly:

```text
Use $ai-director. 下面是我的故事背景、风格参考和分镜，请生成完整《AI短片 Prompt 包》。
```

## Recommended Obsidian Project Layout

```text
AI短片项目/
  闲庭几度秋/
    00_project-overview.md
    01_story-background.md
    02_characters.md
    03_world.md
    04_style-reference.md
    05_storyboard.md
    assets/
```

See [`docs/obsidian-workflow.md`](docs/obsidian-workflow.md) and [`examples/project-template/`](examples/project-template/) for a reusable template.

## Output

The final output is an `AI短片 Prompt 包` containing:

1. Project overview
2. Story and style analysis
3. Storyboard Continuity Report
4. Character Lock, World Lock, Style Lock
5. Standard shot cards
6. Image prompt package
7. Video prompt package
8. QA report

See [`docs/prompt-package-format.md`](docs/prompt-package-format.md) for the full output structure.

## Core Modules

The skill logic is split into small reference modules:

- [`references/input-schema.md`](references/input-schema.md)
- [`references/story-function-analysis.md`](references/story-function-analysis.md)
- [`references/storyboard-continuity.md`](references/storyboard-continuity.md)
- [`references/style-translation.md`](references/style-translation.md)
- [`references/consistency-lock.md`](references/consistency-lock.md)
- [`references/shot-card.md`](references/shot-card.md)
- [`references/prompt-generator.md`](references/prompt-generator.md)
- [`references/image-prompt.md`](references/image-prompt.md)
- [`references/video-prompt.md`](references/video-prompt.md)
- [`references/prompt-qa.md`](references/prompt-qa.md)
- [`references/output-package.md`](references/output-package.md)

For a higher-level explanation, read [`docs/module-overview.md`](docs/module-overview.md).

## Examples

- [`examples/iron-box-letter/`](examples/iron-box-letter/) is a minimal complete sample project.
- [`examples/project-template/`](examples/project-template/) is a blank project template for creators.

## Tests

Manual test cases are in [`tests/`](tests/):

- `minimal-test-case.md`
- `continuity-test-case.md`
- `lock-injection-test-case.md`

These are designed for forward-testing the skill behavior after edits.

## Repository Layout

```text
ai-director/
  SKILL.md
  agents/
  references/
  docs/
  examples/
  tests/
  README.md
  LICENSE
  CONTRIBUTING.md
  CHANGELOG.md
  .gitignore
```

## License

MIT License. See [`LICENSE`](LICENSE).
