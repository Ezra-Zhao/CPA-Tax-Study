# 交叉验证记录 — CPA 仓 2026-12-20 09:55 轮

- 审查模型：DeepSeek（deepseek-chat，异模型审；调用 `python3 ~/workspace/custom-connectors/custom.deepseek/bin/chat.py - deepseek-chat 4096`，prompt 见同目录 prompt.txt）
- 审查范围（4 篇）：
  1. 新文：常用财税常识/遗产赠与信息申报罚第6716条为什么查不到-2001年增设2010年废止的空号与8939表及加州口径.md
  2. 新文：美国税法与保险法/第6716条怎么管-已废止条文a款一万美元与b款五十美元及d款故意漠视百分之五与2010年废止注记及加州口径.md
  3. 补译：常用财税常识/上班挣钱后还能往ABLE账户多存多少-ABLE-to-Work取收入与贫困线较小值与25B抵免及加州口径.md（本轮补译增量）
  4. 补译：CPA备考/第616条矿业开发支出备考核心-发现商业矿藏后开发支出选举扣除与按单位递延及617条勘探分界及加州口径.md（本轮补译增量）
- 断言清单：C1–C13（见 prompt.txt）
- 本地复算：ABLE 算例 min(12,000, 15,060)=12,000、19,000+12,000=31,000、19,000+8,000=27,000；6716 历史算例 3×10,000+2×50=30,100 — 均复算无误。
- 审查重点已明示：第 6716 条为已废止条文，历史罚额不得作现行可罚表述；两篇新文均在标题与正文标明已废止、现行案件不得援引。

## DeepSeek 逐条结论

| Claim | Verdict | Reason |
|---|---|---|
| C1 | CONFIRMED | IRC 6716 was added by EGTRRA §542(b)(4), Pub. L. 107-16, June 7, 2001, imposing penalties for failure to furnish information required under §6018 (estate/gift transfer information). |
| C2 | CONFIRMED | Historical §6716(a) set $10,000 per failure for §6018 information and $500 per failure for §6018(b)(2) information. |
| C3 | CONFIRMED | Historical §6716(b) imposed $50 per failure for failure to furnish written information to persons described in §6018(e) or §6019(b). |
| C4 | CONFIRMED | Historical §6716(c) provided a reasonable-cause exception for failures under (a) or (b). |
| C5 | CONFIRMED | Historical §6716(d) imposed 5% of FMV of property involved for intentional disregard, as of date of death or gift, in lieu of the fixed per-failure tiers. |
| C6 | CONFIRMED | Under EGTRRA §901 sunset and §542(f), §6716 applied only to decedents dying, and gifts/transfers made, after Dec. 31, 2009 — effectively only 2010. |
| C7 | CONFIRMED | §6716 was repealed by Pub. L. 111-312, title III, §301(a), Dec. 17, 2010, 124 Stat. 3300; the repeal applies to estates of decedents dying and transfers made after Dec. 31, 2009, except as otherwise provided. Current Code contains only a repeal note; no current penalty may be imposed under §6716. |
| C8 | CONFIRMED | EGTRRA planned 2010 estate-tax repeal with carryover basis under §1022 (limited step-up); executors reported basis allocations on Form 8939, whose filing deadline closed Jan. 17, 2012. |
| C9 | CONFIRMED | Current information-reporting penalties are led by §§6721, 6722, 6723, 6724, plus special provisions §§6725 and 6726; there is no current dedicated §6716-style estate/gift information penalty. |
| C10 | CONFIRMED | California has no state estate tax and no state-level counterpart to §6716; California's estate/gift taxes were repealed by a 1982 vote, leaving only a federal-linked pick-up tax remnant. §6716 is federal-only in the California coordinate. |
| C11 | CONFIRMED | ABLE accounts are under IRC §529A; the annual contribution limit equals the gift-tax annual exclusion — $19,000 for 2025 and $19,000 for 2026 per Rev. Proc. 2025-32. ABLE-to-Work extra limit = lesser of beneficiary's compensation or prior-year one-person federal poverty line ($15,060 for 2025 contributions, contiguous US), available only if neither beneficiary nor employer contributed to a workplace plan that year. Arithmetic: min(12000,15060)=12000; total 19000+12000=31000; if compensation 8000, total 27000. Saver's Credit under §25B counts up to $2,000 of contributions at 10%–50%, nonrefundable. |
| C12 | CONFIRMED | Exploration expenditures are under IRC §617; development expenditures under §616 begin only after existence of ores/minerals in commercially marketable quantities is disclosed. §616(a) allows an election to deduct development expenditures in the year paid/incurred; absent election they are deferred and amortized by units produced (unamortized balance × units produced in year / estimated recoverable units). §616 does not cover oil and gas wells; exploration amounts deducted may face recapture under §617 on production/disposition. |
| C13 | CONFIRMED | Arithmetic: 3 × $10,000 = $30,000 plus 2 × $50 = $100, total $30,100, before intentional-disregard 5% substitution and reasonable-cause defense, presented only as a historical exercise. |

Overall: PASS

## FLAG 裁定

无 FLAG（13/13 CONFIRMED）。无需一手源裁定、无改稿。

## 终局

**PASS** — 4 篇（新文 2＋补译 2）全部通过异模型审；补译增量只复述原文已有事实，未新增事实或数字。
