# Input整理

Goal: summarize project inputs without generating prompts.

## Inputs

- Story background: synopsis, relationships, core emotion, world, time/place, important props.
- Style references: director, film, cinematography, production design, animation style, keywords.
- Storyboard: shot number, content, action, scene, emotion, shot size, camera move, duration, notes.
- Files: pasted Markdown or Obsidian project Markdown files.

## Process

1. Identify project name from folder name, title, or user-provided name.
2. Extract story summary in one sentence.
3. List core characters, scenes, props, and style references.
4. Count storyboard shots.
5. Create a missing-information list.
6. Do not generate prompts in this step.

## Output

```markdown
## 输入内容整理
- 项目名称:
- 故事一句话概括:
- 核心人物:
- 核心场景:
- 核心道具:
- 当前分镜数量:
- 风格参考列表:
- 缺失信息:
```
