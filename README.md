English | [简体中文](README.zh-CN.md)

# wealth-day-skill

An agent walks you through **Wealth Day**: one day a year reviewing your money in nine blocks, ending with a one-page **Operating Manual** that tells your future self what to do on a bad day, no courage required.

The method comes from Noah ([@antibearthesis](https://x.com/antibearthesis)), "How to master the game of money". Original post:

https://x.com/antibearthesis/status/2130369758831034744

This repo is an independent, reorganised write-up of the method in that public article, not a translation or copy of it, and not affiliated with the author.

Companion explainer videos, the three-lesson series 「钱的游戏」 (in Chinese; playlist: https://www.youtube.com/playlist?list=PLHWTEG2JQOUI):
- Lesson 1, wealth is the number of months you can say no: https://youtu.be/KaIE-oYD8e0
- Lesson 2, 4% of companies created all the wealth: https://youtu.be/ql0FLafGIdI
- Lesson 3, Wealth Day: one day a year, one page of Operating Manual (the flow of this skill): https://youtu.be/OTi4K794sEk

## Not investment advice

The skill is a structured self-review. Its first instructions to the agent are these boundaries:

- **No picks, no timing.** The agent never recommends a specific stock, fund or product, or when to buy or sell. Asked "should I buy X?", it offers a decision card instead.
- **Every number is an example setting.** Runway months, the 10% and 5% limits, the −30% letter trigger, the 7-day wait, the score cutoffs: each comes with the article's reasoning, and **you** choose the value and write down why.
- **Your data stays in the conversation.** Rounded numbers are enough. It never asks for logins, account numbers or connections to a bank or broker.
- **Not only for Americans.** The article's examples are from the US (401(k), IRS). Elsewhere, the agent tells you to replace them with your own country's rules and doesn't make up local tax law.
- **No trades on Wealth Day.** Anything you decide goes on a "Tomorrow" list.

## The nine blocks

| Block | Time | You leave with |
|---|---|---|
| 0 Gather everything | 15 min | every balance, debt (with rate), bill and automatic investment in one place |
| 1 Balance sheet and runway | 45 min | net worth, runway (cash ÷ monthly spending), savings rate |
| 2 Enough and months of freedom | 45 min | your Enough sentence: how many months or years of freedom, what it costs, what for |
| 3 Zero Audit | 45 min | the things that could reset you to zero (leverage, high-interest debt, thin runway, near-term money in stocks, one big position, a forced-sale event), plus the 50% stress test |
| 4 Gap audit and honest mirror | 60 min | your returns vs the same deposits in an index; a six-question self-check (0–2 each), example cutoffs 0–5 / 6–9 / 10–12 → Index Builder / Core-and-Conviction / Business Analyst |
| 5 Portfolio blueprint | 45 min | four layers (runway, index core, conviction sleeve, dry powder), your limits, an automatic contribution |
| 6 Decision cards | 45 min | a seven-line card for every individual stock; **No card, no buy** |
| 7 Crash Letter and rules | 30 min | a letter to the scared future you, opened at the drawdown you choose, with a waiting period and exceptions |
| 8 Operating Manual | 20 min | the one page |

Three ground rules for the day: one notebook, tell the truth, don't trade today.

## What's in the repo

```
skills/
  wealth-day/
    SKILL.md                          boundaries, how the day runs, Blocks 0–8
    templates/operating-manual.en.md  the one-page manual, English
    templates/operating-manual.zh-CN.md  the one-page manual, Chinese
    templates/decision-card.md        seven-line card (English + Chinese)
    templates/crash-letter.md         letter prompts and rules (English + Chinese)
    references/formulas.md            formulas per block, the reason behind every example setting
    references/alex-example.md        the article's fictional Alex, worked through every block
```

## Install

Clone the repo first:

```bash
git clone https://github.com/oldcai/wealth-day-skill ~/wealth-day-skill
```

**Claude Code:** globally in `~/.claude/skills/`, or for one project in `.claude/skills/`.

```bash
# global
mkdir -p ~/.claude/skills
cp -R ~/wealth-day-skill/skills/wealth-day ~/.claude/skills/

# or just the current project
mkdir -p .claude/skills
cp -R ~/wealth-day-skill/skills/wealth-day .claude/skills/
```

**Google Antigravity:** put the skill in your workspace's `.agents/skills/`.

```bash
cd ~/my-wealth-day        # replace with a private folder of your own
mkdir -p .agents/skills
cp -R ~/wealth-day-skill/skills/wealth-day .agents/skills/
```

Then open a new conversation and ask "Which skills are loaded?" to confirm `wealth-day` is there.

## Getting started

Set aside a day (a birthday works well), open a private folder and say: "Let's do Wealth Day." The agent explains the boundaries, asks whether you're a first-timer or a veteran, and goes block by block, showing every calculation and writing a short record after each block. At the end it fills the Operating Manual in your language and offers to save it in that folder.

Starting with $100 is fine: most blocks have a first-timer path.

## Limitations

- The facts and studies behind the method are the article author's citations; they describe the past. See the original post for its sources.
- The six-question self-check is a reflection exercise, not a validated test.
- Fair gap measurement needs your dated deposits and withdrawals; without them, Block 4's gap stays "not measured yet".
- The agent can do arithmetic and explain the method. It can't tell you what the market will do, and it isn't a licensed adviser.

## License

MIT, see [LICENSE](LICENSE).
