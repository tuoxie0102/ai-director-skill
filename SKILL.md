---
name: ai-director
description: Reusable AI short-film director workflow for turning Obsidian scripts, story worlds, style references, and user-provided storyboards into a complete AI image and video prompt package. Use when the user wants to make an AI short film, says they have a script, character bible, worldbuilding notes, style references, shot list, storyboard, or asks for director analysis, style translation, shot cards, image prompts, video prompts, or prompt QA for projects such as narrative shorts, documentaries, teaching cases, or social video scenes.
---

# AI Director

Use this skill as a reusable director layer, not as a project folder. The skill owns workflow, analysis logic, prompt generation logic, and QA rules. User projects own scripts, storyboards, references, image assets, and project-specific notes, usually inside Obsidian.

## Separation Rule

- Keep this skill in a shared Codex skills directory, ideally `C:\Users\Lenovo\.codex\skills\ai-director`.
- Keep projects in the user's Obsidian vault or project folders, for example `Obsidian/AI短片项目/闲庭几度秋/`.
- Never copy this skill into a project folder.
- Read project files as inputs, then produce an `AI短片 Prompt 包` as output in chat unless the user asks to write a file.

Recommended project layout is in `references/obsidian-project-structure.md`.

## Trigger Handling

Use this skill when the user says things like:

- "我要制作一个AI短片，这是我的剧本/人设/分镜..."
- "请根据这个 Obsidian 项目的剧本和分镜生成 Prompt 包"
- "帮我把这个分镜转成图片 Prompt 和视频 Prompt"
- "用 AI Director 分析这个短片项目"

If multiple skills could apply, prefer `ai-director` when the request involves story, worldbuilding, style references, shot cards, image prompts, video prompts, or QA for an AI short-film workflow.

## Required Inputs

Accept any combination of:

- Story background: synopsis, relationships, core emotion, world, time/place, props.
- Style references: director, film, cinematography, production design, animation style, keywords.
- User-provided storyboard or shot list: shot number, content, action, scene, emotion, shot size, camera move, duration, notes.
- Obsidian file paths or pasted Markdown.

Do not invent a storyboard. Analyze, complete, and translate the user's storyboard. If a field is missing, infer conservatively from story and style, and mark it as `系统补全`.

## Workflow

Run the workflow in this exact order:

1. Input整理: read `references/input-schema.md`.
2. Story Function Analysis: read `references/story-function-analysis.md`.
3. Storyboard Continuity Engine: read `references/storyboard-continuity.md`.
4. Style Translation: read `references/style-translation.md`.
5. Consistency Lock: read `references/consistency-lock.md`.
6. Shot Card: read `references/shot-card.md`.
7. Prompt Generator fusion rules: read `references/prompt-generator.md`.
8. Image Prompt: read `references/image-prompt.md`.
9. Video Prompt: read `references/video-prompt.md`.
10. Prompt QA and final package: read `references/prompt-qa.md` and `references/output-package.md`.

For small requests that ask for only one phase, load only the relevant reference file plus any upstream dependency it needs.

## Core Rules

- First analyze like a director, then generate prompts.
- Keep user-provided shot intent intact.
- Separate still image logic from video motion logic.
- Use concrete visual language: visible action, light, texture, composition, lens, movement.
- Avoid abstract filler, style-name stacking, impossible psychology, and multiple conflicting actions in one frame.
- Preserve character, world, and style consistency across every prompt.
- Preserve storyboard continuity across space, character position, character state, prop state, and time state before generating shot cards or prompts.
- Generate prompts from `Character Lock + World Lock + Style Lock + Style Translation + Shot Card`, never from Shot Card alone.
- Include `Prompt Source Trace` after every generated image prompt and video prompt, listing which prompt details came from Character, World, Style, and Shot sources.
- Mark every meaningful inference as `系统补全`.
- Output Chinese and English prompts when generating prompt packages.
- Include negative prompts and model adaptation notes.
- For characters, keep project notes free to include age, but prompt text should prefer visual stage/build/role wording when platform sensitivity matters.

## Project Invocation

When the user gives an Obsidian path, read the relevant Markdown files. If the project folder contains obvious files such as `剧本.md`, `人设.md`, `世界观.md`, `风格参考.md`, `分镜.md`, read them first. If names differ, inspect the folder and choose files by content.

If the user only pastes text, treat it as the current project input.

If essential material is missing, proceed with available inputs and include a `缺失信息` section. Ask a question only when the missing information prevents meaningful output, such as no storyboard content at all.

## First Test

Use `references/minimal-test-case.md` as the smoke test. A valid run must produce project overview, story/style analysis, continuity report, consistency locks, shot cards, image prompts, video prompts, and QA for all four test shots.
