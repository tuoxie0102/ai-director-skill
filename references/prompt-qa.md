# Prompt QA

Goal: check and revise every image and video prompt.

## Checklist

For each shot, check:

- Story function match.
- Continuity Report match.
- Space, character position, character state, prop state, and time state match the current shot card.
- Style Lock match.
- Character Lock match.
- World Lock match.
- Clear subject.
- Clear visual focus.
- Generatable content.
- No conflicting actions.
- No excessive abstraction.
- No generic AI taste.
- Suitable for target model.
- Still prompt describes a decisive frame.
- Video prompt describes start, end, motion, rhythm, and continuity.
- Prompt Source Trace exists for every image and video prompt.
- Source Trace proves Character Lock, World Lock, Style Lock, Style Translation, and Shot Card all affected the prompt.
- Character, World, and Style details appear inside the prompt body, not only in Source Trace.
- Source Trace lists only details that are actually present in the prompt body.
- Prompt body roughly follows the injection priority: 40% Character, 30% World, 20% Style, 10% Shot.
- Removing Character Lock would visibly change the prompt.
- Removing World Lock would visibly change the prompt.
- Removing Style Lock would visibly change the prompt.
- Removing Shot Card would visibly remove the current action, emotion, and visual focus.
- No new space jump, character teleport, prop disappearance, or time confusion introduced by the prompt.

## Output Per Shot

```markdown
### 镜头 N QA
- 通过项:
- 风险项:
- 修改建议:
- 连续性检查:
- Source Trace 检查:
- 注入检查:
- 最终推荐版本:
```

If a prompt fails, provide a corrected version instead of only explaining the problem.
