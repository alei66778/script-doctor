# 短剧剧本医生 Script Doctor

[中文](#中文) | [English](#english)

## 中文

**这是什么**：一个免费工具，专门检查短剧剧本为什么被编辑拒稿。把你的剧本传上去，它逐处找出问题并给出改写示例。

**它查三个最常见的问题**：
1. **像剧情简介，没画面**——通篇概括叙述、心理描写，导演没法拍。例：「她心里很委屈」→ 改成动作台词场景
2. **情绪词堆砌**——崩溃、心如刀割、泪如雨下，演员没法演。换成手抖、摔杯、沉默
3. **爽点不够狠**——反击太温和，对方没慌没损失，观众不解气。加代价、加围观、加失态

**怎么用（不用装软件）**：
1. 打开在线版：https://alei66778.github.io/script-doctor/
2. 上传剧本文件（txt/docx/pdf 都行）或直接粘贴
3. 点「生成诊断指令」，复制后发给任意AI（豆包/ChatGPT/Muse），得到逐处诊断+改写

**装到自己AI里**：下载 SKILL.md 放进你的AI技能目录，说「诊断剧本」即可。

**说明**：提高过稿概率，不保证过稿。姊妹项目：[剧本价值评估台](https://github.com/alei66778/script-value-evaluator)（评估剧本值多少钱）

## English

**What is this**: A free tool that checks why short-drama scripts get rejected by editors. Upload your script; it locates each problem and shows rewrites.

**The three problems it catches**:
1. **Synopsis syndrome** — summary narration and inner monologue, nothing shootable
2. **Emotion-word stacking** — "devastated, heartbroken" labels instead of action and dialogue
3. **Weak payoff** — polite comebacks, the antagonist pays no price, no reversal

**How to use (no install)**:
1. Open https://alei66778.github.io/script-doctor/
2. Upload your script file (txt/docx/pdf) or paste the text
3. Generate the diagnosis prompt, copy it to any AI, get instance-by-instance diagnosis and rewrites

**Install as a skill**: download SKILL.md into your AI agent's skills folder.
Raises your odds; no guarantee of acceptance. Sister project: [Script Value Evaluator](https://github.com/alei66778/script-value-evaluator)

MIT License

## v3 功能 / Features
真人感六维评分、改前改后对比、二次诊断、投稿包、语音试读、爆款对标、多平台口径、历史趋势、项目包zip。
在线版与 Muse 空间版同画面同流程：https://alei66778.github.io/script-doctor/
Muse 用户：把 SPACE-REBUILD.md 发给你的 Muse 即可重建同款空间。
GPT/其他AI：把 SKILL.md 发给它，说「诊断剧本」。
数据来源见 research.md / research-oss.md，更新日志见 CHANGELOG.md。

## v4 功能 / Features
醒目导出栏：改写后一键导出 .md / .txt / 复制全文 / 投稿包zip，iPhone 可存到「文件」。
界面升级：Taste + UI UX Pro Max 审美规范、shadcn/Radix 组件质感、Lucide 图标、Sonner 轻提示、Emil 微交互。
Prominent export bar (md/txt/copy/submission zip) and a UI polish pass.
