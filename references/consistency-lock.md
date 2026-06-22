# Consistency Lock

Goal: create shared constraints for every shot, image prompt, and video prompt.

## Character Lock

For each main character:

- 年龄: project note can include exact or approximate age when user provides it.
- Prompt-safe visual stage: role/build/life stage wording for generated prompts when needed.
- 性别
- 外貌
- 发型
- 服装
- 气质
- 动作习惯
- 表情习惯
- Source: `用户提供` or `系统补全`

## World Lock

- 时代
- 地域
- 建筑风格
- 空间氛围
- 道具体系
- 生活质感
- 色彩环境
- Source notes

## Style Lock

- 摄影
- 灯光
- 色彩
- 构图
- 质感
- 节奏
- 负面限制
- Source notes

## Rule

These locks must be reused in every downstream prompt. If a shot needs an exception, state it explicitly as a shot-level override.
