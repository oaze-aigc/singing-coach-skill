<div align="center">

# 🎵 唱歌教练 Skill

**从跑调到能听：先诊断问题，再给能坚持的练习，不灌鸡汤。**

![触发词](https://img.shields.io/badge/触发词-教我唱歌-1f6feb?style=for-the-badge)
![Muse](https://img.shields.io/badge/Muse-Skill-8957e5?style=for-the-badge)
![License](https://img.shields.io/github/license/oaze-aigc/singing-coach-skill?style=for-the-badge&color=07c160)
![Stars](https://img.shields.io/github/stars/oaze-aigc/singing-coach-skill?style=for-the-badge&color=f0b429)

</div>

---

## 这是什么

一个给 Muse 用的**唱歌教练标准 Skill**（百个 Skill 计划 · 音频音乐类）。触发词：**「教我唱歌」**。

它把流程写死成可复现的工作流：先讲边界、一次问清需求、按步骤执行、交付前逐项验收——不靠临场发挥，不硬承诺做不到的事。

## 安装

把仓库链接发给你的 Muse，说一句：

> 学这个 skill：https://github.com/oaze-aigc/singing-coach-skill

或手动安装：

```bash
git clone https://github.com/oaze-aigc/singing-coach-skill.git
cp -r singing-coach-skill ~/workspace/custom-skills/singing_coach
```

## 使用

装好后直接说触发词，例如：

- 「教我唱歌：KTV 总跑调，发你一段清唱帮我看看问题。」
- 「教我唱歌：气不够，一句唱不完，每天能练 20 分钟。」
- 「教我唱歌：想录一首歌发抖音，帮我选歌和定练习计划。」

## 工作流一览

- **第一步：诊断**：听清唱录音（或描述）定位问题：音准（音高记忆/听辨）、节奏、气息（支撑/换气点）、发声（挤卡/漏气）、音域范围。
- **第二步：基础练习**：气息：腹式呼吸与长音稳定；音准：单音跟唱→音阶→简单旋律，用调音 App 看偏差；节奏：节拍器慢练。
- **第三步：歌曲实战**：选音域合适的歌（原调太高就降调，不丢人）；逐句拆：难句慢练、换气点标注、情绪与咬字；录下来回听对比，标记进步与残留问题。
- **第四步：复盘与进阶**：每周一次录音对比（同一首歌同一段）；音准偏差、气息长度等指标量化；达标后加难度（音域扩展、混声概念、风格技巧），不达标就回基础层补。

## 适合谁

- KTV 总跑调、想唱准的人
- 想提升气息/高音/音色的业余歌手
- 准备录歌/直播唱歌的创作者

## 边界（实话版）

- **不是声乐老师的替代品**：文字/音频指导看不到你的身体状态，长期系统学习建议找线下老师；嗓子疼、嘶哑持续不愈要看医生，不硬练。
- **保护嗓子优先**：不教嘶吼式高音、不鼓励硬顶；练习量循序渐进，疼就停。
- **AI 陪练的边界**：可以听录音给音准/节奏反馈，但细微的共鸣与发声问题判断有限，如实说明；TTS 示范唱歌会跑调，不拿 TTS 当标准示范。
- **不承诺速成**：「7 天唱成歌手」不存在；给的是周计划与可量化的进步指标。

## 文件说明

- `SKILL.md`：Skill 本体（name: `singing_coach`）
- `skills/singing-coach/SKILL.md`：镜像，兼容按目录发现 Skill 的工具
- `skill.yaml`：元数据（版本 0.1.0）
- `CHANGELOG.md`：版本记录

## License

MIT © 2026 oaze-aigc（小羊）
