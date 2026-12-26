---
name: authorized-bounty-workflow
description: Run authorized bug-bounty and prize-bounty work without disqualification — publisher-requirement audit, scope discipline, manual verification, and clean reporting. Use before entering any bounty, contest, or security program.
---

# Authorized Bounty Workflow / 授权赏金工作流

## Rule zero / 零号规则
Authorization comes only from the program's published scope and your filed registration — never from owning a product, knowing an employee, or using the vendor's own tools. Out of scope = stop. / 授权只来自项目范围与报备，超范围立即停。

## Publisher-requirement audit / 发布者需求审计（防判废核心）
Before creating anything, extract from the brief:
1. Publisher's real need and judging mechanism (who judges, blind rounds, scoring formula).
2. Hard indicators: format, length, file/entry requirements, deadlines per round.
3. Prohibited items and disqualification triggers (authorship checks, reused material, entry fees, format mismatches).
4. Boundaries: what must not be touched, claimed, or promised.
Build a checklist from these four; self-check against it before submitting. A failed self-check means do not submit yet. / 先拆需求/硬指标/禁项/评审机制成清单，自检不过不提交。

## Security bounty discipline / 安全赏金纪律
- Register/file first, read scope, red lines, and severity grading before any testing.
- Low impact, rate-controlled: no data modification/deletion, no payments, no bulk real-user data, no brute force.
- AI output is a lead, never evidence. Manually reproduce with minimal proof before reporting.
- Reports: complete, desensitized, no exaggeration; never publish, sell, or exploit findings.
- Declare your exit IPs truthfully in the filing; undeclared IPs can be treated as unauthorized testing.

## Prize bounty discipline / 奖金赏金纪律
- Free entry only unless the owner explicitly approves a fee; never stake, advance funds, or pay to bid.
- Create original work in-session; keep authorship records clean; second-edit final files before packaging.
- Verify package consistency (README, metadata, commit/version) before submission.
- Study winners and non-winners after each round; record every rejection cause so it never repeats.

## Income honesty / 收益诚实
Prize = severity × asset value × review outcome; low-severity, duplicate, and out-of-scope findings commonly pay $0. Count income only when received and verified. No guaranteed wins, ever. / 到账才算收入，不保证中奖。

## Checklist / 自检清单
- [ ] Scope and filing verified, exit IP declared
- [ ] Publisher audit checklist built and passed
- [ ] Manual reproduction done, evidence minimal and desensitized
- [ ] Owner approval obtained before submission
- [ ] Rejection causes logged; claim promptly if awarded

## Disclaimer / 免责声明
Workflow guidance only, not legal advice. No guarantee of awards or income. You are responsible for authorization, scope compliance, and your submissions. / 仅提供流程学习，不构成法律意见，不保证奖金或收益；授权与合规责任自负。
