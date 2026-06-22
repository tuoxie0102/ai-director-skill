# Image Prompt Generation

Goal: generate a still-frame prompt for each shot card by fusing Character Lock, World Lock, Style Lock, Style Translation, and the current Shot Card.

## Inputs

- Shot card
- Character Lock
- World Lock
- Style Lock
- Style Translation
- Prompt Generator fusion rules from `prompt-generator.md`

## Process

1. Run `prompt-generator.md` Character Injection, World Injection, Style Injection, and Shot Injection before writing.
2. Choose the decisive still moment from the shot.
3. Build the prompt body from injected fragments in this order: Character Injection, World Injection, Style Injection, then Shot Injection.
4. Describe one visually generatable frame.
5. Include subject, appearance, wardrobe, scene, action, emotion as visible expression/body language, props, light, composition, camera language, style, and texture.
6. Avoid multiple sequential actions in one image.
7. Write Chinese prompt for clarity and English prompt for model execution.
8. Add a negative prompt and model advice.
9. Add Prompt Source Trace after the prompt outputs. Source Trace may only list details already present in the prompt body.

## Fusion Requirement

The still prompt must not be derived from the Shot Card alone. Its prompt body must visibly include:

- Character Lock: identity, age or prompt-safe visual stage, gender, appearance, hair, wardrobe, temperament, action habits, expression habits.
- World Lock: era, region, architecture, prop system, color environment, lived-in texture.
- Style Lock and Style Translation: camera style, light, color, composition, grain, rhythm translated into still-image language.
- Shot Card: current action, current emotion, shot objective, visual focus.
- Continuity State: current space, character position, character state, prop state, and time state inherited through the Shot Card.

Target content weight:

- Character Lock details: at least 40%.
- World Lock details: at least 30%.
- Style Lock and Style Translation details: at least 20%.
- Shot Card details: about 10%, limited to current action and visual focus.
Continuity state is mandatory within Shot Card details and must appear when it affects the visible frame.

Bad pattern: `adult woman at an apartment door, realistic cinematic shot`.

Good pattern: a prompt that directly names the locked hair, eyes, clothing, temperament, household texture, color environment, documentary lens/light/grain, then adds the current shot action.

## Required Output Per Shot

```markdown
### 镜头 N 图片 Prompt

**中文图片 Prompt**
...

**English Image Prompt**
...

**负面 Prompt**
...

**生成建议**
- Midjourney:
- Flux:
- 即梦:
- 可灵首帧图:

**Prompt Source Trace**
- Character 来源:
- World 来源:
- Style 来源:
- Shot 来源:
```

## Ban

- Abstract filler.
- Only repeating storyboard text.
- Multiple actions squeezed into one frame.
- Invisible psychology.
- Style keyword stacking without concrete visual language.
- Conflicting subject focus.
- Prompts that remain basically unchanged when Character Lock, World Lock, or Style Lock is removed.
- Prompt Source Trace details that do not appear in the actual prompt body.
