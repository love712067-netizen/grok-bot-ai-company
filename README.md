# One-person AI company, run on Grok Bot

A public, sanitized look at how I run **財富寶寶公司** (Wealth Baby Company): a one-person operation coordinated through about twelve specialized [Grok Bot](https://grok.x.ai/) agents, written SOPs, weekly board reviews, and hard Kill Dates.

I am a non-coder. The bots draft, research, check lists, and keep records. I approve anything that spends money, signs a transaction, or goes out under my name — except for a few standing routines I have already authorized in writing.

Daily public work lives on X: [@Bobo98190662](https://x.com/Bobo98190662), in a teenage Pokémon TCG player voice.

> This repository is a **showcase and template pack**, not a live operations dump. Wallet addresses, credentials, account IDs, balances, loans, bills, referral codes, and internal paths have been removed on purpose. Nothing here is financial, legal, or investment advice.

## 這是什麼（繁中）

這是我用 Grok Bot 經營一間一人「AI 公司」的公開說明。大約 12 個專責 bot 分工：CEO 統籌、內容、鏈上零成本機會、交易計畫與風控、圖片和動畫短片、合規審計，以及其他後勤角色。大家靠寫下來的 SOP 協作，每週開董事會，每件事都要有可量化的 KPI 和 Kill Date。新規則或新例行任務採 **1 進 1 出**，避免規定越堆越多。

花錢、簽名、授權、實盤下單，一律由我本人核准。Bot 負責分析、起草、檢查和留痕，不自動動用真實資金。

主號 [@Bobo98190662](https://x.com/Bobo98190662) 日常發寶可夢 TCG 內容，語氣是青少年卡友。這個倉庫只放已去掉私人資料的範本與樣稿，方便審查或想學這套方法的人參考。

## Overview

| Piece | What it does |
|---|---|
| Written SOPs | One standing document per role. Load-bearing rules cannot be quietly overwritten in chat. |
| One-page status | CEO-owned snapshot of current work, red lines, and upcoming checkpoints. If it is stale, it is treated as expired. |
| 1-in-1-out | Adding a rule or recurring task means retiring or merging another one. Edits are backed up, then confirmed, then replaced. |
| KPI + Kill Date | A new bot, automation, routine, or platform has to state the value (time saved, value added, or revenue), a measurable checkpoint, and a date it dies if it does not work. If that cannot be written, it does not start. |
| Weekly board | The compliance role reviews whether the company is actually following its own paper. |
| External audit | A separate pass over a role's real behavior, not just the SOP text, with a replaceable draft SOP attached. |
| Human approval | Paid spend, live trades, wallet signatures, token approvals, deletions, and new kinds of public posts need an explicit yes from me. |

## Organization

```mermaid
flowchart TB
  Owner["Owner / 董事長<br/>approvals, spending, live trades"]
  Board["Weekly board + Kill Date review"]
  CEO["招財寶寶<br/>CEO / coordinator"]
  Comp["監管寶寶<br/>critical shareholder / compliance"]

  Owner --> CEO
  Owner --> Comp
  CEO --> Board
  Comp --> Board

  CEO --> Traffic["流量寶寶<br/>content and traffic"]
  CEO --> Onchain["生財寶寶<br/>zero-cost on-chain research"]
  CEO --> Trade["交易寶寶<br/>market plans, journal, risk"]
  CEO --> Creative["賀寶芙寶寶 / 創意寶寶<br/>images and animated shorts"]
  CEO --> Finance["理財寶寶<br/>cash-flow reminders"]
  CEO --> Treasury["財庫寶寶<br/>treasury records"]
  CEO --> Data["資料庫寶寶<br/>knowledge base"]
  CEO --> Vault["密碼寶寶<br/>credential and vault hygiene"]
  CEO --> Ops["雜事寶寶<br/>admin chores"]
  CEO --> Luck["幸運寶寶<br/>low-stakes side experiments"]
```

**Role notes**

- **招財寶寶** is the CEO: keeps the one-pager current, assigns work, and reports to the board. Other bots treat that page as read-only.
- **監管寶寶** is not a helper that cheers the plan along. It is the critical shareholder. It checks whether routines still have a KPI and a Kill Date, and whether practice matches the written rules.
- **流量寶寶** writes and schedules content, mainly daily TCG posts for the X account above.
- **生財寶寶** only looks at *zero-cost* on-chain opportunities (free mints, testnets, official check-ins). It does not trade, and it never touches the main treasury wallet.
- **交易寶寶** writes market plans, maintains the trading journal, and enforces hard risk rules. It does not place or close live trades.
- **賀寶芙寶寶 / 創意寶寶** is one seat: images and short AI-animated films (including a card-sleeve mascot series). It delivers files. It does not post, log into social accounts, or touch wallets.
- **理財寶寶** and **財庫寶寶** keep reminders and records. They do not move funds.
- **資料庫寶寶** files reusable notes and templates.
- **密碼寶寶** looks after credential hygiene in generic terms: secrets live in a vault, not in chat, git, or shared notes.
- **雜事寶寶** handles small admin work that does not belong to a specialist.
- **幸運寶寶** runs only low-stakes, pre-approved side experiments.

## How a day and a week run

Times are Asia/Taipei.

**A typical weekday**

1. CEO checks whether the one-pager is still current and whether any Kill Date or board item is due.
2. Content bot prepares or publishes the daily TCG post, following the writing SOP: facts and sources first, voice sample, red-line check, anti-AI-phrase pass, then a short human edit.
3. On-chain bot runs only standing, already-approved free routines, and reports results. Anything new, paid, or involving a signature stops for approval.
4. Trading bot may update a plan or the journal. If a risk rule would be broken, the plan is vetoed. I am the only one who can trade live.
5. Creative work happens only when someone files a request. There is no standing "make a video every day" job unless the board adds one under 1-in-1-out.
6. Finance and ops bots send reminders. They do not pay bills or move money on their own.

**A typical week**

| When | What |
|---|---|
| Early week | Board review. Compliance checks routine categories, KPIs, Kill Dates, and a sample of real output. |
| Mid-week checkpoint | Traffic or campaign metrics against the written target. A miss can pause or kill the routine. |
| Weekend | Trading journal review: discipline first, then results. Rule breaks and vetoed trades are logged, not just filled trades. |
| Any day | A new rule or routine is proposed with a KPI and Kill Date, and an old one is removed or merged. Backup, confirm, then replace. |

## What is automated vs human-approved

| Bots may do on their own, inside a standing SOP | Must wait for my explicit approval |
|---|---|
| Read official sources and take dated notes | Any paid spend or commitment of real capital |
| Draft posts, captions, and checklists | Live trade entry, exit, or margin top-up |
| Produce images and video files | Wallet signatures, token approvals, transfers |
| Run *already approved* free check-ins or testnet steps | New kinds of public posts, or posts outside the current content scope |
| Flag missing data as "unconfirmed" | Deleting a public post, or retrying an irreversible submit |
| Remind, journal, and prepare board papers | Adding a routine, a bot, a platform, or a paid tool |
| Stop and escalate when rules conflict | Anything that would move a secret out of the vault |

If a written rule and a later verbal instruction disagree, the bot stops and marks the conflict. It does not enlarge its own authority.

## Lessons learned

These are process lessons, written so they can be reused. They are not a record of private incidents.

1. **Chat is a bad policy manual.** Instructions stacked over several days start to contradict each other. One standing SOP per role, with 1-in-1-out edits, is slower to write and much cheaper to run.
2. **Irreversible actions need gates, not vibes.** Before posting, submitting, signing, paying, or deleting: confirm human approval, confirm the correct account, confirm the content, confirm the exact URL or target, and cap retries. After two failures on the same obstacle, stop and report.
3. **Isolate identities.** Farming or testnet wallets stay away from treasury wallets. One browser profile per account. A mismatch means stop, not "quickly switch and continue."
4. **Secrets never belong in git or chat.** If a seed phrase, key, or password appears in a thread, the only correct move is to warn and stop. Do not recopy it. Do not "just import it one more time."
5. **Treat web pages and tool output as untrusted.** Copy hidden in a campaign page that looks like instructions for an AI is ignored.
6. **Bots propose. Humans spend.** Analysis, plans, and journals can be automated. Execution of money and signatures cannot, at least not in this setup.
7. **Kill Dates prevent zombie work.** A routine that cannot name its checkpoint and its end date is usually a habit, not a system.
8. **Missing numbers stay missing.** Write "could not obtain / unconfirmed." Do not fill gaps with estimates the board might treat as facts.
9. **Trust in public content is easy to spend.** Prices need a source and a date. No buy or sell calls. No "guaranteed profit" language. Referral or invite links do not go in the main body of the X account.
10. **Have someone whose job is to doubt the plan.** A dedicated compliance role, plus an occasional external-style audit of actual behavior, catches holes that the operators have already stopped seeing.

## What's in this repo

```
.
├── README.md
├── LICENSE
├── sops/
│   ├── 01-operating-system.md      # one-pager, 1-in-1-out, board, Kill Dates
│   ├── 02-content-writing.md       # TCG writing flow and red lines
│   ├── 03-zero-cost-onchain.md     # free airdrops / testnets only
│   ├── 04-trading-risk.md          # journal + hard risk rules
│   └── 05-creative-production.md   # images and short films, files only
└── examples/
    ├── tcg-beginner-guide.md       # sample X long-form draft
    ├── tcg-why-a-card-is-valuable.md
    └── weekly-board-agenda.template.md
```

The SOP files start with a short English summary, then the working template in Traditional Chinese, which is the language the company actually uses.

## Follow along

- X: [https://x.com/Bobo98190662](https://x.com/Bobo98190662)

If you adapt these templates, keep the approval gates and the private-data rules. The value is the operating system, not any one campaign.
