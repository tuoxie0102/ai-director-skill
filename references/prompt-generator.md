# Prompt Generator Injection Rules

Goal: make every image prompt and video prompt physically contain the locked character, world, and style information. Source Trace is only an audit trail; it does not count as injection.

## Required Inputs

Before writing any prompt body, read all four sources:

1. Character Lock
2. World Lock
3. Style Lock and Style Translation
4. Current Shot Card

If a source exists, its injected details must appear inside the actual prompt text, not only in Prompt Source Trace.

The Current Shot Card must include continuity state inherited from the Storyboard Continuity Report. Treat current space, character position, character state, prop state, and time state as part of Shot Injection.

## Injection Formula

Every generated prompt must be built from injected fragments:

`Prompt Body = Character Injection + World Injection + Style Injection + Shot Injection`

Target content weight:

- Character Injection: at least 40%
- World Injection: at least 30%
- Style Injection: at least 20%
- Shot Injection: about 10%

This is a priority rule, not a word-count exercise. The shot card supplies the current action; the locks supply the visual foundation.

## Generation Pipeline

### 1. Character Injection

Extract concrete visible details from Character Lock and write them into the prompt body.

Must inject when the character appears:

- 年龄 or prompt-safe visual stage
- 性别
- 外貌
- 发型
- 穿着
- 气质
- 动作习惯
- 表情习惯

Do not replace a detailed character lock with a generic role label.

Example:

- Character Lock: `深色中长发, 眼下略疲惫, 温柔熟练, 针织衫, 递东西时双手`
- Prompt body must contain concrete equivalents such as: `dark medium-length hair`, `tired eyes`, `soft knitted cardigan`, `gentle experienced caregiver`, `offering the item with both hands`.
- Bad: `adult woman caregiver`.

If a trait is not visible because of framing, inject the visible subset and state the omitted trait in Source Trace.

### 2. World Injection

Extract concrete environmental details from World Lock and write them into the prompt body.

Must inject:

- 时代
- 地域
- 建筑风格
- 道具体系
- 色彩环境
- 生活质感

Do not replace a detailed world lock with a generic location.

Example:

- World Lock: `普通住宅楼, 旧小区, 水汽, 油烟, 布料褶皱, 生活磨损`
- Prompt body must contain concrete equivalents such as: `worn apartment corridor`, `lived-in interior`, `subtle humidity in the air`, `faint cooking-oil haze`, `creased household fabrics`, `realistic signs of daily use`.
- Bad: `apartment door`.

The world injection should ground every prop and location mentioned by the shot card.

### 3. Style Injection

Extract concrete visual execution details from Style Lock and Style Translation and write them into the prompt body.

Must inject:

- 摄影风格
- 灯光风格
- 色彩风格
- 构图风格
- 颗粒感
- 节奏感
- 焦段 or lens tendency when relevant

Do not replace a detailed style lock with generic "cinematic realism".

Example:

- Style Lock: `低饱和, 暖黄色, 轻颗粒, 纪录片感, 35mm`
- Prompt body must contain concrete equivalents such as: `low saturation color palette`, `warm amber practical lighting`, `subtle film grain`, `documentary realism`, `35mm lens`.
- Bad: `realistic cinematic shot`.

For image prompts, translate rhythm into still-frame choices such as restrained composition, observational distance, or quiet negative space. For video prompts, translate rhythm into movement speed, hold duration, camera restraint, and action pacing.

### 4. Shot Injection

Extract only current-shot variables from the Shot Card:

- 当前动作
- 当前情绪 as visible behavior
- 当前镜头目标
- 当前视觉重点
- 当前空间
- 当前人物位置
- 当前人物状态
- 当前道具状态
- 当前时间状态
- 当前景别/运镜/时长/声音 if provided

Shot Injection customizes the locked foundation and preserves continuity. It must not dominate the prompt.

If the Shot Card conflicts with Character, World, or Style Lock, flag the conflict in QA. Do not silently overwrite the locks.

## Prompt Body Construction

Write prompt bodies in this order unless the target model needs a different syntax:

1. Character phrase: the locked character as visible in this shot.
2. World phrase: the locked environment and material texture around the character.
3. Style phrase: camera, light, color, composition, grain, rhythm.
4. Shot phrase: the current action, emotion, visual focus, and for video, start/end motion.

The final wording should read naturally, but the hidden construction must follow the injection order.

## Prompt Source Trace

After every image prompt and every video prompt, output a source trace:

```markdown
**Prompt Source Trace**
- Character 来源: [traits from Character Lock injected into the prompt body]
- World 来源: [traits from World Lock injected into the prompt body]
- Style 来源: [traits from Style Lock and Style Translation injected into the prompt body]
- Shot 来源: [current-shot details injected from this Shot Card]
```

Source Trace must list only details that actually appeared in the prompt body. If a detail is listed in Source Trace but absent from the prompt body, QA must fail the prompt.
Shot 来源 must include any continuity state that affects the prompt body, especially prop ownership/state, character position, and time/light state.

## Failure Conditions

The prompt generator fails if:

- The prompt body is mostly a paraphrase of the Shot Card.
- Character Lock appears only in Source Trace.
- World Lock appears only in Source Trace.
- Style Lock appears only in Source Trace.
- A detailed lock is reduced to generic wording, such as `woman`, `apartment`, `cinematic`, or `realistic`.
- The prompt drops continuity state from the current shot card, such as a held prop, opened object, seated/standing posture, or time-of-day carryover.
- Removing Character Lock would not visibly change the prompt.
- Removing World Lock would not visibly change the prompt.
- Removing Style Lock would not visibly change the prompt.

When failure happens, regenerate the prompt with stronger injection rather than adding more Source Trace.
