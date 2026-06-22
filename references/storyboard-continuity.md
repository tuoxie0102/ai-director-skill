# Storyboard Continuity Engine

Goal: maintain real spatial, action, prop, character, and time continuity across the user's storyboard before shot cards and prompts are generated.

Run this module after Story Function Analysis and before Character Lock / World Lock / Shot Card.

## Inputs

- Original storyboard / shot list
- Story Function Analysis
- Story background, world, time/place, props, and character information from Input整理

## State Ledger

For every shot, maintain a state ledger:

- 当前空间: location, sub-location, entrance/exit points, room/street orientation when known.
- 当前人物位置: each character's position in the space, screen direction, distance to key props or other characters.
- 当前人物状态: posture, held objects, physical condition, emotional/behavioral state that affects continuity.
- 当前道具状态: where each important prop is, who holds it, whether it is open/closed, visible/hidden, used/unused, damaged/intact.
- 当前时间状态: time of day, elapsed time, weather/light change, temporal jump if any.

## Continuity Checks

Check each shot against the previous shot and the next shot:

- 空间跳跃: location changes without transition, motivation, or explicit cut.
- 动作冲突: an action starts from an impossible prior state.
- 人物瞬移: character position changes without movement, cut logic, or spatial explanation.
- 道具消失: important prop vanishes, changes owner/location/state, or appears without setup.
- 时间错乱: time of day, elapsed time, lighting, weather, or sequence order changes without explanation.
- 方向混乱: screen direction reverses when continuity should be preserved.
- 状态回滚: opened/closed, seated/standing, wet/dry, injured/uninjured, holding/not holding changes without cause.

## Repair Rules

Do not rewrite the user's storyboard. Propose minimal continuity repairs:

- Add a transition note.
- Add a bridging action inside the current shot card.
- Clarify character position.
- Carry prop state forward.
- Mark a time jump explicitly.
- Add `系统补全` for inferred state continuity.
- If a jump is intentional, label it as `有意跳切` and preserve it.

## Output: Continuity Report

```markdown
## Storyboard Continuity Report

### 连续性总览
- 空间连续性:
- 人物位置连续性:
- 人物状态连续性:
- 道具状态连续性:
- 时间连续性:

### 状态台账
#### 镜头 N
- 当前空间:
- 当前人物位置:
- 当前人物状态:
- 当前道具状态:
- 当前时间状态:
- 与上一镜头的连续关系:
- 与下一镜头的连续关系:
- 系统补全:

### 连续性问题
#### 问题 N
- 类型: 空间跳跃 / 动作冲突 / 人物瞬移 / 道具消失 / 时间错乱 / 方向混乱 / 状态回滚
- 涉及镜头:
- 问题描述:
- 风险:
- 修正建议:
- 是否改写分镜事件: 否 / 需要用户确认
```

## Downstream Requirement

Shot Card must inherit the continuity state ledger. Image and video prompts should use the current shot's space, character position, prop state, and time state so the sequence does not look like unrelated random images.
