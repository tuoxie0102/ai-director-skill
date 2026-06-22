# Installation

## Install as a Codex Skill

Copy this repository folder to your Codex skills directory:

```text
C:\Users\<your-user>\.codex\skills\ai-director
```

The installed folder must contain:

```text
ai-director/
  SKILL.md
  agents/
  references/
```

## Verify

Start a new Codex session and invoke:

```text
Use $ai-director. 请说明你能处理什么类型的 AI 短片项目。
```

If the skill is available, Codex should load AI Director and follow the workflow described in `SKILL.md`.
