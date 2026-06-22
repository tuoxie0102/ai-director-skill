# Output Package

Goal: deliver one complete `AI短片 Prompt 包`.

## Structure

```markdown
# 《项目名》AI短片 Prompt 包

## 1. 项目总览
- 项目名称:
- 故事一句话概括:
- 核心情绪:
- 风格方向:
- 镜头数量:
- 预计总时长:

## 2. 故事与风格分析
### 故事功能分析摘要
### Storyboard Continuity Report
### 风格翻译结果
### Character Lock
### World Lock
### Style Lock

## 3. 标准镜头卡
### 镜头 1
...

## 4. 图片 Prompt 包
### 镜头 1 图片 Prompt
**中文图片 Prompt**
...
**English Image Prompt**
...
**负面 Prompt**
...
**生成建议**
...
**Prompt Source Trace**
- Character 来源:
- World 来源:
- Style 来源:
- Shot 来源:
...

## 5. 视频 Prompt 包
### 镜头 1 视频 Prompt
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
...
**Prompt Source Trace**
- Character 来源:
- World 来源:
- Style 来源:
- Shot 来源:
...

## 6. QA 报告
### 镜头 1 QA
...
```

## Delivery Rule

By default, output the package in chat. Write it to a Markdown file only when the user asks, and place generated deliverables in the relevant project folder, not inside the skill folder.
