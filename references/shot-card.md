# Standard Shot Card

Goal: convert user storyboard entries into AI-generation-ready shot cards.

Use the Storyboard Continuity Report as a required input. Shot cards must carry continuity state, not only visual design.

## Process

For each shot:

1. Preserve original storyboard content.
2. Add story function from Story Function Analysis.
3. Add continuity state from Storyboard Continuity Engine.
4. Fill missing production fields from style and consistency locks.
5. Mark inferred fields with `系统补全`.
6. Keep one main visual focus per shot.

## Shot Card Schema

```markdown
### 镜头 N
- 原始分镜内容:
- 镜头叙事功能:
- 连续性状态:
  - 当前空间:
  - 当前人物位置:
  - 当前人物状态:
  - 当前道具状态:
  - 当前时间状态:
- 画面主体:
- 场景:
- 人物动作:
- 情绪状态:
- 视觉重点:
- 景别:
- 构图:
- 光线:
- 镜头焦段:
- 运镜:
- 预计时长:
- 声音提示:
- 系统补全说明:
```

## Constraints

- Do not add new story events.
- Do not combine multiple storyboard shots into one shot card.
- If one still frame cannot contain all actions, choose the decisive moment for image prompts and reserve the action change for video prompts.
- Do not ignore continuity repairs. If the Continuity Report flags a risk, reflect the repair in the shot card or mark it for user confirmation.
- Carry prop state forward unless the storyboard explicitly changes it.
