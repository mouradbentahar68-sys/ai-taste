# ai-taste

给编程 AI 用的参考材料。内容是 UI、动效、视觉和视频方面的具体规则与链接，用来减少生成结果里那种千篇一律的「AI 味」。

把某一节或某个链接直接交给 Codex、Gemini、ChatGPT 这类工具，比只说「做得高级一点」有用。

## 目录

- [ui/anti-ai-slop-handbook.md](ui/anti-ai-slop-handbook.md) — 界面去 AI 味：反模式、CSS 令牌、布局、文案、自检清单
- [ui/motion-and-components.md](ui/motion-and-components.md) — 动效和展示向组件库，以及怎么把具体链接交给 AI
- [video/astra-pv-playbook.md](video/astra-pv-playbook.md) — 让多模态编程助手做宣传片、预告和代码出片

## 怎么用

1. 做后台、表格、工作台：把 `ui/anti-ai-slop-handbook.md` 里对应章节贴进项目的 `AGENTS.md`，或在任务开头附上文件链接。需要整页约束时，用手册第 5 节的重构约束头。
2. 做落地页、作品集、展示页：从 `ui/motion-and-components.md` 里挑 1–2 个具体组件 URL，连同页面用途一起给 AI。
3. 做 PV / 预告：先按 `video/astra-pv-playbook.md` 写分镜和时间轴，再让模型按指定渲染栈出片。改片时指出具体时间点和元素。

一次只给当前任务需要的那一份。整库一起塞进去，模型容易抓不住重点。
