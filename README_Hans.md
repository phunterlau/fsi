# fsi — FSI 外语操练技能

<p align="center">
<pre align="center">
 ▄▄▄▄▄▄  ▄▄▄▄  ▄▄▄▄▄ 
 █      █▀   ▀   █   
 █▄▄▄▄▄ ▀█▄▄▄    █   
 █          ▀█   █   
 █      ▀▄▄▄█▀ ▄▄█▄▄ 
</pre>
</p>

<p align="center">
  <a href="https://github.com/phunterlau/fsi"><img src="https://img.shields.io/github/stars/phunterlau/fsi?style=flat&logo=github&color=181717&logoColor=white" alt="GitHub" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="MIT License" /></a>
  <a href="#快速开始"><img src="https://img.shields.io/badge/%F0%9F%A4%96%20Agent-Claude%20Code%20%2F%20Gemini-8b5cf6" alt="Agent Compatible" /></a>
  <a href="#推荐模型"><img src="https://img.shields.io/badge/Model-Haiku%20%7C%20Flash%20(fast)-00bcd4" alt="Fast Model" /></a>
  <a href="SKILL.md"><img src="https://img.shields.io/badge/FSI%20Method-Pattern%20Drills-ff6b00" alt="FSI Method" /></a>
</p>

<p align="center"><code>/fsi</code></p>

<p align="center">
  <strong>每天五分钟，就在你已经打开的工具里。</strong><br/>
  <em>代码在编译，你刚学会了法语虚拟式。</em>
</p>

<p align="center">
  <a href="#快速开始"><img src="https://img.shields.io/badge/试试看-30%20秒-black?style=for-the-badge" alt="Try It" /></a>
  <a href="SKILL.md"><img src="https://img.shields.io/badge/完整协议-SKILL.md-0969da?style=for-the-badge" alt="Skill Docs" /></a>
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <strong>简体中文</strong>
</p>

---

## `/fsi` 是什么，为什么用它

**FSI 方法**（Foreign Service Institute，美国外交学院）由美国国务院开发，通过高频次句型操练——替换、变换和情境练习——训练外交官的外语能力。这是通过结构化重复建立口语流利度最有效的方法之一。

`/fsi` 把这套方法搬进你的编程终端。工程师不会在等编译的时候打开 Duolingo——但会在已经打开的终端里输入 `/fsi`。没有 App，没有订阅，没有打卡焦虑。

**一条命令，三十次操练，真实进步——趁 CI 在跑的时候。**

---

## 一次练习长什么样

```
You: /fsi

French · A2 · Session 8

▶  Continue
   Switch language or level

→
```

```
You: (enter)

Je voudrais _____ s'il vous plaît.
I'd like _____ please.
[ʒə vudʁɛ]

Cue 1 → a window seat
```

```
You: Je voudrais une place côté fenêtre s'il vous plaît.

✓  Cue 2 → the menu
```

```
You: Je voudrais la carte s'il vous plaît.

✓  Cue 3 → a coffee
```

遇到不认识的词？输入 `h` 即可获得帮助，不会打断操练节奏：

```
Cue 4 → a seat near the window

You: h seat

  seat = une place / un siège

Cue 4 again → a seat near the window
```

```
...

[ʒə vudʁɛ] — stress on the last syllable, drops flat.
Cue 6 → something sparkling

...

↩ from last time → a room with a view
```

```
You: Je voudrais une chambre avec vue s'il vous plaît.

✓  Cue 8 → ...
```

完成 20 个正确替换后，操练切换：

```
Now: transform the sentence.

Make it negative.

Cue 1 → Je voudrais une table pour deux.
```

```
You: Je ne voudrais pas de table pour deux.

✓  Cue 2 → Je voudrais le menu du déjeuner.
```

完成 10 个正确变换后：

```
You're at a café. The waiter is waiting.
Use today's phrase →
```

```
You: Bonjour, je voudrais un crème et un croissant s'il vous plaît.

✓
```

```
Done. 20 sub + 10 transform · Je voudrais · 3 errors
```

---

## 快速开始

**Claude Code**
```
/plugin marketplace add phunterlau/fsi
/plugin install fsi@phunterlau/fsi
```
然后在任意会话中输入 `/fsi`。

**Gemini CLI**
```bash
git clone https://github.com/phunterlau/fsi
gemini extensions install ./fsi
```

**任何 ACP 兼容的 Agent**
```bash
git clone https://github.com/phunterlau/fsi
# 将你的 agent 指向 SKILL.md
```

---

## 工作原理

| 阶段 | 内容 |
|------|------|
| **启动** | 读取 `~/.fsi_practice/` 会话历史，或检测首次运行 |
| **入门选择** | 选择语言（法语 / 西班牙语 / 德语 / 其他），通过示例句子自评等级 |
| **替换操练** | 围绕核心句型完成 20 次正确重复。附带 IPA 发音指南，每 5 次有节奏提示，穿插往期 SRS 复习题 |
| **变换操练** | 完成 10 次正确重复。同一句型，不同结构——否定、时态变换、被动语态、语域转换（按等级） |
| **情境练习** | 一个真实场景：用今天的句型应对实际情况 |
| **总结与等级评估** | 保存会话。连续 3 次高质量练习（≥90% 准确率 + ≥80% SRS 召回率）后建议升级 |

会话状态保存在 `~/.fsi_practice/` 中——每次操练都在前一次的基础上积累。

---

## 操练特色

| 特色 | 说明 |
|------|------|
| **回声法** | IPA 发音指南 + 先大声读再输入 |
| **替换操练** | 20 次重复，用不同词汇填充核心句型 |
| **变换操练** | 10 次重复，改变句子结构——否定、时态、语态、语域 |
| **节奏提示** | 每 5 次重复给出发音和语调提示 |
| **间隔重复** | 往期复习题穿插在操练中 |
| **直接反馈** | "错了。再来："——不写长篇解释 |
| **`h` 帮助系统** | 输入 `h`、`h [词]`、`h pronunciation`、`h grammar`——一行回答，继续当前题 |
| **情境输出** | 每次练习以一个符合你等级的真实场景结束 |
| **被动等级评估** | 跨会话追踪错误率和 SRS 召回率 |
| **升级建议** | 连续 3 次高质量练习后建议升级——从不建议降级 |

---

## 各等级变换类型

| 等级 | 练习内容 |
|------|----------|
| **A1** | 陈述句 → 疑问句 |
| **A2** | 肯定 → 否定，现在时 → 近将来时 |
| **B1** | 现在时 → 复合过去时，直接引语 → 间接引语 |
| **B2** | 主动 → 被动，让步（虚拟式），非正式 → 正式 |
| **C1** | 名词化，正式语序倒装，情态动词转换 |

---

## 支持的语言与等级

| 语言 | 等级 |
|------|------|
| 法语 | A1 · A2 · B1 · B2 · C1 |
| 西班牙语 | A1 · A2 · B1 · B2 |
| 德语 | A1 · A2 · B1 · B2 |
| 其他任何语言 | 直接输入——教练会适配 |

---

## 推荐模型

操练的节奏取决于响应速度——慢教练会打断节奏。请使用快速轻量模型：

| 平台 | 推荐模型 |
|------|----------|
| Claude Code | `claude-haiku-4-5-20251001` |
| Gemini CLI | `gemini-3.1-flash` |

两者都能保持操练流畅、成本几乎为零。避免使用大型推理模型——速度是操练的一部分。

---

## 会话文件

所有状态保存在本地。无需账户，无需云同步。

```
~/.fsi_practice/
├── profile.json      # 语言、等级、会话次数、连续天数
├── history.json      # 每次操练记录
└── srs_bank.json     # 间隔重复题库
```

---

## OpenClaw / ACP

fsi 兼容 [OpenClaw](https://github.com/openclaw/openclaw) 和任何 ACP 兼容的 Agent 运行器。详见 `AGENTS.md`。

---

## 更新日志

**1.0.0** — 首次发布。
