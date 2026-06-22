# Video Prompt Generation

Goal: turn each shot card and still prompt into motion-aware video prompts by fusing Character Lock, World Lock, Style Lock, Style Translation, and the current Shot Card.

## Inputs

- Shot card
- Image prompt
- Character Lock
- World Lock
- Style Lock
- Style Translation
- Prompt Generator fusion rules from `prompt-generator.md`

## Process

1. Run `prompt-generator.md` Character Injection, World Injection, Style Injection, and Shot Injection before writing.
2. Define starting frame using locked character, world, and style.
3. Define ending frame using the current shot objective and visual focus.
4. Describe character motion change without changing locked identity, wardrobe, or world elements.
5. Describe camera movement and rhythm from Style Lock and Style Translation, adjusted by the Shot Card.
6. Add environment dynamics from World Lock.
7. Add diegetic sound atmosphere from Shot Card and World Lock.
8. Add motion restrictions to prevent model drift.
9. Keep the shot duration realistic.
10. Add Prompt Source Trace after the prompt outputs. Source Trace may only list details already present in the prompt body.

## Fusion Requirement

The video prompt must not be a longer rewrite of the Shot Card or Image Prompt. Its prompt body must visibly include:

- Character Lock: locked visible traits and habitual movement/expression.
- World Lock: stable time, place, architecture, props, color environment, lived-in texture.
- Style Lock and Style Translation: cinematography, lighting, color, composition, grain, rhythm, motion tendency.
- Shot Card: start/end action, current emotion, shot objective, visual focus, duration, sound.
- Continuity State: current space, character position, character state, prop state, and time state inherited through the Shot Card.

Target content weight:

- Character Lock details: at least 40%.
- World Lock details: at least 30%.
- Style Lock and Style Translation details: at least 20%.
- Shot Card details: about 10%, limited to current action, start/end state, visual focus, duration, and sound.
Continuity state is mandatory within Shot Card details and must appear when it affects motion, props, light, or character position.

For video, locks must remain stable across the entire shot. The shot card may animate the locked character in the locked world with the locked style, but it must not redesign them.

## Required Output Per Shot

```markdown
### 镜头 N 视频 Prompt

**中文视频 Prompt**
...

**English Video Prompt**
...

**运动控制说明**
...

**镜头时长建议**
...

**负面 Prompt**
...

**适配建议**
- 可灵:
- Runway:
- Veo:
- 即梦视频:

**Prompt Source Trace**
- Character 来源:
- World 来源:
- Style 来源:
- Shot 来源:
```

## Rules

- Video prompt is not a longer image prompt.
- It must describe how the image moves from beginning to end.
- Do not over-choreograph short shots.
- Do not describe off-screen events as already visible.
- Keep character identity, wardrobe, and setting stable.
- Prefer physical behavior over emotion labels.
- Prompt must visibly change if Character Lock, World Lock, or Style Lock is removed.
- Prompt Source Trace details must appear in the actual prompt body.
