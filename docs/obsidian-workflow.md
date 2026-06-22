# Obsidian Workflow

AI Director Skill is reusable. Project files stay in Obsidian; the skill stays in Codex.

## Separation

- Skill: workflow, analysis logic, prompt generation logic.
- Project: scripts, storyboards, style references, character notes, image assets.

Do not copy the skill into every project.

## Recommended Project Folder

```text
AI短片项目/
  Project Name/
    00_project-overview.md
    01_story-background.md
    02_characters.md
    03_world.md
    04_style-reference.md
    05_storyboard.md
    assets/
```

## Calling From Codex

```text
Use $ai-director.
项目路径：D:\path\to\Obsidian\AI短片项目\Project Name
请生成完整《AI短片 Prompt 包》。
```

Codex should read the project Markdown files, run the skill workflow, and return the prompt package in chat unless you ask it to write a file.
