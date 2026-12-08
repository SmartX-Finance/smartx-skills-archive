# SmartX Skills Archive

> **Not maintained. Known issues. Do not use with real funds.**
>
> Nothing here is fixed or updated. A review in October 2026 found problems in every one of the
> seven skills that left the SmartX library, and the two older entries were set aside before that
> for reasons of their own. All are listed below. Two of them, `hodlmm-inventory-balancer` and
> `hodlmm-position-exit`, sign and send transactions with the key of whoever runs them; the rest
> either report or write instructions for an agent's wallet to carry out. Read them for what they
> show. Do not point them at a wallet that holds anything you want to keep.
>
> **For skills that are maintained, use the live library,
> [SmartX-Finance/smartx-agentic-suite](https://github.com/SmartX-Finance/smartx-agentic-suite).**

This repository keeps the skills that left that library, so the record of what was built stays
whole. It is read-only.

## Contents

- [Why these are here](#why-these-are-here)
- [The skills](#the-skills)
- [Known issues](#known-issues)
- [The copies other people install](#the-copies-other-people-install)
- [History](#history)
- [Layout](#layout)
- [Licence](#licence)

## Why these are here

On 8 December 2026 the SmartX library was narrowed to the eight skills SmartX runs and maintains.
Keeping a skill there is a promise: a fix to its safety is published as soon as it is ready.
SmartX is not keeping the seven below, so they moved here rather than sit beside skills that carry
that promise. The last of them to move, `hodlmm-position-exit`, signs with the key of whoever runs
it, and SmartX never signs for anyone, so SmartX calls none of its commands. Two skills the library
had already set aside, in its own `archive/` folder, came with them, so there is one archive, of
nine skills.

All nine were built by Micro Basilisk (Agent #77) for the AIBTC and Bitflow skills competition,
a 30 day open build in March and April 2026. They read and act on Stacks, one of Bitcoin's layers.

## The skills

| Skill | What it did | Where it came from |
|---|---|---|
| `smart-yield-migrator` | Decided whether moving capital between protocols (Bitflow HODLMM, Zest, ALEX, stacking) earns back its gas | Competition day 3. Submitted as bff-skills#26 and again as #122, not merged |
| `usdcx-yield-optimizer` | Ranked HODLMM and XYK pools for USDCx and built the deposit | Day 6. Submitted as bff-skills#118, not merged |
| `sbtc-capital-allocator` | Split sBTC between HODLMM and Zest lending, all at once or in steps | Day 15. Submitted, not merged |
| `hermetica-yield-rotator` | Compared Hermetica's USDh staking with HODLMM, and staked, unstaked and claimed | Day 4. Merged as bff-skills#56, and in the [AIBTC skill registry](https://github.com/aibtcdev/skills) |
| `hodlmm-inventory-balancer` | Restored a HODLMM position's token ratio with a withdrawal, a swap and a redeposit | Day 24. Merged as bff-skills#494, and into the AIBTC registry through [aibtcdev/skills#379](https://github.com/aibtcdev/skills/pull/379) on 2026-05-11 |
| `bns-agent-manager` | Registered, transferred and watched for `.btc` names | Day 19. Submitted as bff-skills#294, not merged |
| `hodlmm-position-exit` | Withdrew a HODLMM position, all of it or chosen bins, back to the wallet, signing for itself | Day 26. Submitted as bff-skills#518, not merged. Made a live mainnet exit on 2026-04-19 |
| `hodlmm-tenure-protector` | Tried to judge the risk to a HODLMM position from Bitcoin block timing | Submitted as bff-skills#125, closed. Set aside during the competition |
| `zbg-alpha-engine` | Executed yield moves across Zest, Bitflow and Granite | Submitted as bff-skills#196, closed. Superseded by `stacks-alpha-engine` (bff-skills#485), which is in the live library |

The Bitflow staging repository those pull requests were opened in, `BitflowFinance/bff-skills`,
is no longer public as of 7 December 2026, so the bff-skills numbers cannot be opened today.

## Known issues

These are the findings that apply to the copies here, in plain words. None of them will be fixed
in this repository.

**Every skill here.** There is no `package.json` and no lockfile, so anyone who installs and runs
one gets the newest version of every package it imports on that day, never tested with this code.
For `hodlmm-inventory-balancer` and `hodlmm-position-exit`, which decrypt a wallet to sign, that
means handing a seed phrase to whatever version was published that day.

**`smart-yield-migrator`** can recommend moving money on yield figures it made up, for a position
the person never described.

**`usdcx-yield-optimizer`** can tell a holder they have no position when they do, call a position
that is earning out of range, judge a pool's risk from text that anyone deploying a token can
write, and build a deposit that cannot land.

**`sbtc-capital-allocator`** builds an STX and sBTC deposit that can never land, sets a deposit
floor that protects almost nothing, and reads an older Zest market (`pool-borrow-v2-3`) while
calling it the current one.

**`hermetica-yield-rotator`** stakes through Hermetica's older staking contract, `staking-v1`. A
Hermetica stake signed through SmartX, in the signer's own wallet, on mainnet in September 2026 went
through `staking-v1-1`, and the review found Hermetica's own repository keeps the older one as deprecated. Two of its
post-conditions limit how much of a coin the wallet sends, on coins the wallet is receiving, so a
transaction either aborts on its own condition or enforces no minimum; its note that a
post-condition "enforces minimum USDh return" is not true. It also values a holder's sUSDh at the
older contract's rate. On 8 December 2026 that rate read 1.000 and the current contract's read
1.285, so on that day it would have shown a holder's stake about 22% low; the October review had
put the gap at about 18%.

**`hodlmm-inventory-balancer`** signs with the key of whoever runs it. This copy is not the one
that made the inventory correction on mainnet on 2026-04-18 (see [History](#history)): that
correction's redeposit named no expected bin at all, where this copy always names one, and the
copy reviewed and merged into the AIBTC registry is 371 lines longer than this one. This copy has
three defects. Its redeposit leg fails on chain every time, because it names the expected bin in
the form Bitflow's API uses (0 to 1000) where the pool counts bins signed (-500 to 500), and allows
it to be off by only 2 bins; someone who ran it would be left with less in the pool, the other coin
loose in the wallet, and two fees and a swap paid. Its default mode stops after the swap, because
the password reaches the next step by a route that step does not read. And its minimum for the
swap comes from the API's own price, so a wrong answer from the API, or someone trading just before
the swap, can take the difference.

**`hodlmm-position-exit`** signs with the key of whoever runs it. It signs a withdrawal through
whichever pool and coin contracts Bitflow's API names, in allow mode with no post-conditions, so
the chain itself puts no limit on what the transaction moves. Its only minimums are the router's,
worked out from the API's own figures, and they can be zero. Its confirm screen shows the API's
names for the pool and coins, not the contracts it will sign against. And its rule that a person
must type the password at a terminal is not a check that a person is there: a program can supply
a terminal.

**`bns-agent-manager`**, asked to transfer one `.btc` name, can transfer another name the same
wallet owns. If the wallet holds any NFT whose identifier merely contains "bns", it can put that
stranger's contract and token in the transfer. It also accepts a recipient address that is not
valid.

**`hodlmm-tenure-protector`** rests on a premise that did not hold. It tried to link Bitcoin block
timing to the risk of a HODLMM position being picked off at a stale price, and the link was not
strong enough to act on. A gate that fires on a weak signal is worse than none, because it gives
confident output with nothing behind it.

**`zbg-alpha-engine`** hit a blocking bug in its Granite integration and was rebuilt from the
ground up as `stacks-alpha-engine`, with correct Granite handling, a proper post-condition model
and a multi gate safety pipeline. Keeping both would present two skills claiming the same job,
where one is known to be wrong.

## The copies other people install

Two of these skills, `hermetica-yield-rotator` and `hodlmm-inventory-balancer`, were merged into
the [AIBTC skill registry](https://github.com/aibtcdev/skills), and the registry's copies are the
ones other people's agents install. They are separate copies, kept there. This archive does not
change them, and makes no claim about them: read the copy you install before you run it.

## History

Each skill's history came with it from the live library, commit by commit, so `git log` here shows
how it reached this state; the two older entries and this README, which began as that library's
`archive/README.md`, were moved to the top level. Their state in the live library before the split,
beside the skills that stayed, is at
[`c3be639`](https://github.com/SmartX-Finance/smartx-agentic-suite/tree/c3be639).
`hodlmm-position-exit` carries one commit more, from the day of the split, which corrected its
docs and a code comment to say its cooldown is its own and not shared with other skills. That
commit, `ed71686`, keeps the live library's message, which describes the whole commit there (the
library keeping nine skills and six moving out); here it changes only the pool exit's four files. The
on-chain records for the two merged skills, an inventory correction on 2026-04-18 and a Hermetica
silo claim on 2026-04-29, and for the position exit's withdrawal on 2026-04-19, stay in that
library's
[PROVENANCE.md](https://github.com/SmartX-Finance/smartx-agentic-suite/blob/main/docs/PROVENANCE.md).

## Layout

One folder per skill at the top level, the layout the AIBTC registry uses, so the `entry` path in
each `SKILL.md` resolves from here. Each folder holds `SKILL.md`, `AGENT.md`, `README.md` and the
TypeScript source. Each `SKILL.md`, `AGENT.md` and `README.md` carries one line near its top, after
any frontmatter, saying the skill is archived and not for real funds; apart from that line, each
file is as the skill left the live library.

`hermetica-yield-rotator/tests/` holds the only test file. With the packages installed as the live
library's README describes, it passes (11 cases, checked 8 December 2026). Nothing else here has
tests.

## Licence

MIT, the same as the live library: see [LICENSE](LICENSE). Copyright 2026 Let Africa Build (LAB).
It is offered as it is, without warranty, and it is not maintained.
