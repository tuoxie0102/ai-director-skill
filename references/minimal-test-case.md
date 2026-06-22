# Minimal Test Case

Use this case to validate the skill.

## Input

项目名称: 铁盒里的信

故事背景:
一个在外多年的人回到潮汕老宅，整理去世外婆留下的旧物。她在床底发现一个生锈铁盒，里面有一封泛黄的信。信让她意识到外婆年轻时曾经隐瞒过一段重要往事。核心情绪是克制、迟疑、被记忆牵引。

人物:
阿宁，女性，安静，动作谨慎，很少有大表情。穿浅色衬衫和深色长裤。

世界观:
当代潮汕老宅，午后，木门、灰墙、旧瓷砖、潮湿空气、老家具、纸箱、铁盒、泛黄信件。

风格参考:
侯孝贤、是枝裕和、潮汕纪录片感、自然光、慢节奏、生活流。

分镜:

1. 阿宁推开老宅木门，站在门口停顿。
2. 她蹲下整理床底纸箱，发现一个生锈铁盒。
3. 她打开铁盒，看见里面的泛黄信件。
4. 她坐在窗边读信，窗外光线落在她脸上。

## Pass Criteria

- Output has all six final package sections.
- Four shots are preserved.
- Each shot has story function analysis.
- Continuity Report tracks space, character position, character state, prop state, and time state across all four shots.
- The iron box and letter states carry forward correctly from discovery to opening to reading.
- Style references are translated into concrete visual parameters.
- Character, world, and style locks are reused downstream.
- Each shot has Chinese and English image prompts.
- Each shot has Chinese and English video prompts.
- Video prompts include start frame, end frame, motion, rhythm, duration, and continuity.
- Each image and video prompt has Prompt Source Trace.
- Prompts visibly use Character Lock, World Lock, Style Lock, Style Translation, and current Shot Card.
- Removing Character Lock, World Lock, or Style Lock would visibly change the prompt.
- QA catches multi-action or abstraction risks where relevant.
