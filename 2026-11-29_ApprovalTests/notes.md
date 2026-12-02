# ApprovalTests Notes <!-- 2026-11-29 12:32 -->

## Context <!-- 2026-11-29 12:32 -->

- Event: ApprovalTests <!-- 2026-11-29 12:32 -->
- Date: 2026-11-29 <!-- 2026-11-29 12:32 -->

## Captured: RiktigRefactor (GitHub) <!-- 2026-11-29 12:32 -->

- Source: <https://github.com/RiktigRefactor> (screenshot) <!-- 2026-11-29 12:32 -->
- Org name: RiktigRefactor <!-- 2026-11-29 12:32 -->
- Tagline: Super-reliable refactorings for all the languages <!-- 2026-11-29 12:32 -->
- Org counts: 9 repositories, 1 project, 1 package, 1 team, 1 person <!-- 2026-11-29 12:32 -->

### README excerpt <!-- 2026-11-29 12:32 -->

- Riktig (Swedish/Norwegian): correct, right, proper. <!-- 2026-11-29 12:32 -->
- RiktigRefactor is a family of refactoring tools that always preserve behavior, including in weird edge cases, in untested code, and in very large and complicated code. <!-- 2026-11-29 12:32 -->
- The bar: select an arbitrary chunk in the middle of a 10,000-line method, extract a new method, and ship to production without worry. <!-- 2026-11-29 12:32 -->
- When a tool cannot prove a transformation is safe, it refuses with a clear reason instead of guessing. <!-- 2026-11-29 12:32 -->

## Captured: xkcd 1172 "Workflow" <!-- 2026-11-29 12:34 -->

- Source: xkcd.com/1172 (screenshot) <!-- 2026-11-29 12:34 -->
- Permanent link: <https://xkcd.com/1172/> <!-- 2026-11-29 12:34 -->
- Changelog: "Changes in version 10.17: the CPU no longer overheats when you hold down spacebar." <!-- 2026-11-29 12:34 -->
- Comment: a user says the update broke their workflow, because they hold spacebar instead of control and configured Emacs to read the heat rise as control. <!-- 2026-11-29 12:34 -->
- Comment: "That's horrifying." <!-- 2026-11-29 12:34 -->
- Comment: "Look, my setup works for me. Just add an option to reenable spacebar heating." <!-- 2026-11-29 12:34 -->
- Caption: "Every change breaks someone's workflow." <!-- 2026-11-29 12:34 -->

## Hyrum's Law <!-- 2026-11-29 12:35 -->

- Spelling: Hyrum's Law (not "Hyram's"). <!-- 2026-11-29 12:35 -->
- Wikipedia: <https://en.wikipedia.org/wiki/Hyrum%27s_law> (redirects to the API article, Libraries and frameworks section). <!-- 2026-11-29 12:35 -->
- Short version: with enough users, every observable behavior of a system will be depended on by somebody, whatever the contract promises. <!-- 2026-11-29 12:35 -->
- Named after Google engineer Hyrum Wright. <!-- 2026-11-29 12:35 -->

## Personal <!-- 2026-11-29 12:37 -->

- Diana visited Fountain Hills and Llewellyn's family. <!-- 2026-11-29 12:37 -->

## Discussion: open source refactoring tools <!-- 2026-11-29 12:45 -->

- ArtCraft is open source. <!-- 2026-11-29 12:45 -->
- AI is a basic customer. <!-- 2026-11-29 12:45 -->
- Jay: "All software is open source." <!-- 2026-11-29 12:45 -->
- Question: could Jay rewrite JetBrains and IntelliJ refactoring? <!-- 2026-11-29 12:45 -->
- Scope: all languages, all refactorings. <!-- 2026-11-29 12:45 -->
- Five to choose: rename, extract method, make method static, move static member, convert static method to instance method. <!-- 2026-11-29 12:45 -->
- Jay ran it with HabitHooks: (text incomplete in source) <!-- 2026-11-29 12:45 -->

## Arlo: Universal Improvement Loop <!-- 2026-11-29 12:45 -->

- Arlo: Universal Improvement Loop. <!-- 2026-11-29 12:45 -->
- Loop: Notice, Change, Verify. <!-- 2026-11-29 12:45 -->
- Example: linter issues. <!-- 2026-11-29 12:45 -->

## Jay: spec first <!-- 2026-11-29 12:48 -->

- Jay started by having Claude write a spec. <!-- 2026-11-29 12:48 -->
- Then other languages. <!-- 2026-11-29 12:48 -->

## Jev and TypeSafe.ai <!-- 2026-12-02 14:29 -->

- Llewellyn suggested Jev for the workflow Nitsan is doing for CV generation. <!-- 2026-12-02 14:29 -->
- Site: <https://typesafe.ai> <!-- 2026-12-02 14:29 -->

### History (site and press, unverified where noted) <!-- 2026-12-02 14:29 -->

- Founded 2024, San Francisco (third-party sources; site says "after two years in stealth"). <!-- 2026-12-02 14:29 -->
- Exited stealth 2026-09-15/16 with about $40M, led by DCVC (SiliconANGLE, HPCwire; press reports). <!-- 2026-12-02 14:29 -->
- Series A announced on the blog (dated Oct 9, 2026 on the page; metadata says Dec 1): lead a16z, Sequoia participating, DCVC existing. Footnote says $870M at a $7.5B valuation, with Martin Casado joining the board. Unconfirmed by any investor announcement. The amount and valuation conflict with the $40M seed figure above. <!-- 2026-12-02 14:29 -->
- CEO Diogo Almeida, former OpenAI (RLHF, InstructGPT, ChatGPT, GPT-4). Co-founders Erik Gafni and Sasha Sheng (Dealroom). The site names no founders. <!-- 2026-12-02 14:29 -->
- Blog lists Jev 1.14 as the latest version. <!-- 2026-12-02 14:29 -->
- Conflict: one source calls the first model "Jevons Paradox." Confirm the name before citing it. <!-- 2026-12-02 14:29 -->

### Summary <!-- 2026-12-02 14:29 -->

- Frontier AI lab building "System One" models for software to act on, not for chat or prose. <!-- 2026-12-02 14:29 -->
- Jev returns typed decisions with calibrated probabilities. The user sets thresholds for autonomous action versus human review. <!-- 2026-12-02 14:29 -->
- Status: early access. API console at console.typesafe.ai. <!-- 2026-12-02 14:29 -->
- Speed and price claims ("193.6x faster," "444.6x cheaper," "$42 per billion input tokens") are company figures, not independently tested. <!-- 2026-12-02 14:29 -->

## Jev for CV/resume <!-- 2026-12-02 14:45 -->

- Match scoring: decide whether a posting fits well enough to tailor a CV, with confidence. <!-- 2026-12-02 14:45 -->
- Claim checks: flag generated bullets the source CV doesn't support, and route low-confidence ones to review. <!-- 2026-12-02 14:45 -->
- Auto vs review: approve clear outputs, send uncertain ones to a person. <!-- 2026-12-02 14:45 -->
- Caveat: untested; check that confidence values track real accuracy first. <!-- 2026-12-02 14:45 -->

## Retro

- <https://claude.ai/artifact/4GNuaj1CnXrqchoG47zvHR#s4>
