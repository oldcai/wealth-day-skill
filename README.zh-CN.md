[English](README.md) | 简体中文

# wealth-day-skill

让 agent 陪你过一遍 **Wealth Day**：一年拿出一天，分九块把自己的钱复盘一遍，最后得到一页 **操作手册**（Operating Manual）——将来的你不需要鼓起勇气，照着做就行。

方法出自 Noah（[@antibearthesis](https://x.com/antibearthesis)）的文章《How to master the game of money》，原帖：

https://x.com/antibearthesis/status/2130369758831034744

本仓库是对这篇公开文章方法的独立整理和重写，不是原文的翻译或转载，和原作者没有关联。

配套讲解视频，系列「钱的游戏」共 3 节课（播放列表：https://www.youtube.com/playlist?list=PLHWTEG2JQOUI）：
- 第 1 节课 财富是你能说「不」的月数：https://youtu.be/KaIE-oYD8e0
- 第 2 节课 4% 的公司创造了全部财富：https://youtu.be/ql0FLafGIdI
- 第 3 节课 一年一天，写出一页「操作手册」（就是本 skill 的流程）：https://youtu.be/OTi4K794sEk

## 不构成投资建议

这是一套结构化的自我复盘。skill 给 agent 的第一段指令就是这几条边界：

- **不荐股，不择时。** agent 不推荐任何具体的股票、基金或产品，也不说什么时候买卖。你问「要不要买 X」，它会改为陪你填一张决策卡。
- **所有数字都是示例设定。** 跑道月数、10% 和 5% 的上限、跌 30% 开信、等 7 天、自测分界线：每一个都附上原文的理由，由**你**来定数，并写下你的理由。
- **你的数据只留在对话里。** 填个大概的数就够了。不会要账户密码、完整账号，也不会让你连接银行或券商。
- **不只适用于美国。** 原文以美国为例（401(k)、IRS）。在其他国家，agent 会提醒你按本地规则替换，不会自己编当地的税法。
- **当天不交易。** 当天做出的决定先写进「明天清单」。

## 九块

| 块 | 时长 | 产出 |
|---|---|---|
| 0 汇总 | 15 分钟 | 所有余额、负债（含利率）、账单、已在跑的自动投资，放在一处 |
| 1 资产负债与跑道 | 45 分钟 | 净资产、跑道（现金 ÷ 月支出）、储蓄率 |
| 2「够了」与自由月数 | 45 分钟 | 你的「够了」那句话：要多少个月或年的自由、要花多少钱、用来做什么 |
| 3 归零审计 | 45 分钟 | 可能让你归零的几件事（杠杆、高息负债、跑道太短、近几年要用的钱在股市、单一重仓、会逼你低点卖出的事），加上五成测试 |
| 4 差距审计与自测 | 60 分钟 | 你的收益和「同样的钱同一天买指数」比；6 道题每题 0–2 分，示例分界 0–5 / 6–9 / 10–12 → 指数建设者 / 核心加信念 / 企业分析者 |
| 5 四层组合蓝图 | 45 分钟 | 四层（跑道、指数核心、信念仓、备用弹药），你的上限，自动投入 |
| 6 决策卡 | 45 分钟 | 每只个股一张 7 行的卡；**没有卡，不买** |
| 7 崩盘信与规矩 | 30 分钟 | 一封写给将来害怕的自己的信，跌到你定的幅度才打开，写明等几天、哪些例外 |
| 8 一页操作手册 | 20 分钟 | 那一页 |

当天三条规矩：只用一个本子；说实话；当天不交易。

## 仓库里有什么

```
skills/
  wealth-day/
    SKILL.md                             边界、当天怎么走、Block 0–8
    templates/operating-manual.en.md     一页操作手册，英文
    templates/operating-manual.zh-CN.md  一页操作手册，中文
    templates/decision-card.md           7 行决策卡（中英）
    templates/crash-letter.md            崩盘信提示和规矩（中英）
    references/formulas.md               每块的计算公式，每个示例设定背后的理由
    references/alex-example.md           原文虚构人物 Alex 的完整示例数字
```

## 安装

先把仓库克隆到本机：

```bash
git clone https://github.com/oldcai/wealth-day-skill ~/wealth-day-skill
```

**Claude Code**：全局放 `~/.claude/skills/`，或只给某个项目放 `.claude/skills/`。

```bash
# 全局
mkdir -p ~/.claude/skills
cp -R ~/wealth-day-skill/skills/wealth-day ~/.claude/skills/

# 或只给当前项目
mkdir -p .claude/skills
cp -R ~/wealth-day-skill/skills/wealth-day .claude/skills/
```

**Google Antigravity**：放进工作目录的 `.agents/skills/`。

```bash
cd ~/my-wealth-day        # 换成你自己的私人文件夹
mkdir -p .agents/skills
cp -R ~/wealth-day-skill/skills/wealth-day .agents/skills/
```

装好后新开一个对话，问一句「当前加载了哪些 skills？」，确认 `wealth-day` 在。

## 怎么开始

空出一天（生日就很合适），打开一个私人文件夹，对 agent 说：「我们来过 Wealth Day。」它会先讲清边界，问你是第一次还是老手，然后一块一块走：每个计算都把数代进去给你看，每块结束写一段小结。最后用你的语言填好操作手册，问你要不要存到这个文件夹里。

只有 100 块钱起步也没关系：大多数块都有给新手的走法。

## 局限

- 方法背后的事实和研究是原文作者引用的，说的都是过去。出处见原帖。
- 6 道自测题是帮你反思的，不是经过验证的能力测试。
- 要公平地算差距，需要你带日期的每笔存取记录；没有的话，第 4 块的差距就记「还没算」。
- agent 能算数、能讲清方法，但说不了市场会怎么走，也不是持牌顾问。

## License

MIT，见 [LICENSE](LICENSE)。
