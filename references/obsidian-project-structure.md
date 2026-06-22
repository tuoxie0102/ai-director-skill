# Obsidian Project Structure

Keep one reusable skill and many independent projects.

## Skill Location

Recommended global skill path:

`C:\Users\Lenovo\.codex\skills\ai-director`

This lets Codex discover the skill automatically in later sessions.

## Project Location

Projects should live in the user's Obsidian vault or normal project folders. Recommended pattern:

```text
Obsidian Vault/
  AI短片项目/
    闲庭几度秋/
      00_项目说明.md
      01_故事背景.md
      02_人物设定.md
      03_世界观.md
      04_风格参考.md
      05_分镜.md
      references/
      assets/
    不要老是喝奶茶/
    潮汕纪录片/
    教学案例/
```

## Call Pattern

The user can invoke the reusable skill with:

`我要制作一个AI短片。请使用 AI Director Skill。项目文件在：<项目路径>。请读取剧本、人设、世界观、风格参考和分镜，生成完整 Prompt 包。`

The user can also paste Markdown directly:

`我要制作一个AI短片。下面是剧本、风格参考和分镜，请使用 AI Director Skill 处理。`

## Project File Detection

When given a folder, inspect Markdown filenames first. Prefer files with names containing:

- `故事`, `剧本`, `梗概`, `背景`
- `人物`, `角色`, `人设`
- `世界观`, `场景`, `地点`
- `风格`, `参考`, `美术`, `摄影`
- `分镜`, `镜头`, `shot`, `storyboard`

Read only relevant project files. Do not treat generated prompt packages or unrelated notes as source unless the user asks.
