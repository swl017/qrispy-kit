---
name: research
description: Conduct primary-source technical, market, operational, or process research and write verified analysis reports. Enforces primary-source verification (no search-summary claims, exact open-source commit/release pinning, honest separation of blocked/unobtained sources), deep prose analysis in the user's language (principles, bottlenecks, SOTA by verification maturity, development direction) rather than raw quote dumps, balanced counter-arguments for process/governance/methodology claims, and mechanical quote verification against archived sources. Use whenever the user asks to research, survey, compare systems/technologies, or analyze a development process or standard.
when_to_use: '"조사해 줘", "심층 조사", "기술 비교", "동향 조사", "찬반 분석", "SOTA 조사", "야전 사례 조사", "원문 검증", technical survey, OSINT research, comparative technology or process analysis.'
argument-hint: "[topic, scope, or ticket id]"
---

# Primary-source research and analysis

Produce a research report that the user can explain, defend, and cite without hidden gaps. Do not repeat the rules of `qrispy:anti-slop` (comprehension and ownership), `qrispy:cite` (reading `CITE.md`), or `qrispy:paper-pdf-download` (fetching paywalled academic PDFs through a browser); invoke and combine with them as needed.

## 1. Check repository layout and scope first

1. Read the repository's `CLAUDE.md` (or `AGENTS.md`) and `<ticket root>/METHOD_LOCAL.md` to follow its report storage folder, archive folder for primary PDFs/sources, metadata note conventions, naming rules, and link checks.
2. Fix the exact domain boundary before collecting sources (for example, aerial UAVs vs. UGVs, or a specific product class). Do not pull off-scope platforms or topics into tables or conclusions.
3. If the work is tracked in a QRISPY ticket (`qrispy:ticket`), record scope, storage, and slice order decisions in `q_questions.md` before writing long reports.

## 2. Acquire and verify primary sources

Never treat a search-engine summary or secondary blog post as a verified fact.

1. **Verify identity before archiving.** Check arXiv `/abs/<id>`, the PDF front page, or the patent cover page directly to confirm the real title, first author, assignee/publisher, date, and page count before saving or citing. Search summaries frequently misattribute patent assignees, arXiv IDs, or first authors.
2. **Archive freely accessible primary sources** (official reports, datasheets, patents, arXiv preprints, laws/standards) into the repository's archive folder and register their metadata notes if the repository keeps them. For subscription academic publishers, hand off to `qrispy:paper-pdf-download`.
3. **Pin open-source code versions.** When citing or capturing open-source code (for example flight stacks or libraries), never record only a moving branch name such as `main` or `master`. Record the exact **commit SHA**, commit date, and the **corresponding stable release tag** (noting whether the captured file is identical to that release).
4. **Never bypass access controls.** If a site returns HTTP 403, requires login/CAPTCHA, or sits in a closed channel (such as private Telegram), stop immediately without bypassing. Delete any empty file left behind and list the source honestly in a dedicated `[미확보·수동 확인 필요]` (unobtained / manual check needed) section with its URL and blocking reason.

## 3. Analyze in prose — never dump raw excerpts

1. **Write the body in the user's language as structured engineering/operational analysis**, not a wall of translated or raw English quotes.
   - For **technologies and mechanisms**, explain: (a) working principle, (b) core technical bottlenecks and failure modes, (c) SOTA with explicit verification maturity, and (d) actionable design/development direction for the target system.
   - For **systems/products**, compare concrete engineering axes and trade-offs rather than copying brochure bullets; leave undisclosed figures (such as unit price) explicitly unmarked/undisclosed rather than guessing.
   - For **field/operational surveys**, synthesize root constraints into concrete operational principles (CONOPS).
2. **Separate fact, verification maturity, and opinion.** Clearly tag what comes directly from a verified source (`[조사 사실]`) with section/page/line references versus the agent's synthesis or recommendation (`[검토 의견]`), per `qrispy:anti-slop` rule 4. Always distinguish:
   - vendor/manufacturer official claims and patent specifications,
   - simulation-only academic SOTA,
   - real-flight / third-party field-validated evidence.
3. **Require balanced counter-arguments.** Whenever analyzing a development process, governance model, methodology, or touted technology trend, present **supporting evidence**, **counter-arguments / structural failure modes / hidden assumptions** (such as supply-chain, QC, safety, certification, or scale-up limits), and a **practical synthesis/trade-off model**, all backed by primary sources.
4. **Move verbatim quotes into collapsible `<details>` blocks.** Place the exact source excerpts used to back each section inside a `<details>` table at the end of that section so the main narrative stays readable while every factual claim remains auditable.

## 4. Mechanically verify every quote

Do not eyeball quote accuracy.

1. Write a verification script (under the ticket's `evidence/verify_<slice>_quotes.py` when in a ticket) and run it with `python3 -B`, saving its output next to it (`*.out.txt`).
2. Extract text directly from every archived PDF (`pdftotext`) or captured source file and verify **100% PASS (0 failed)** for every backticked verbatim quote (`"..."`) in the report.
   - Handle formatting artifacts strictly without weakening substring matching: normalize Unicode (NFC/NFKC), soft hyphens, hyphenated line breaks, and page breaks; for two-column USPTO patent PDFs, crop left and right columns separately (`pdftotext -x … -W …`) so center line numbers and opposing columns do not interleave; for Korean statutory PDFs with mid-word line wraps, apply whitespace-collapsed exact character comparison only to Hangul quotes.
3. Re-run the verification script after any report edit or file rename, and run the repository's own lint/link checks before handing off.

## 5. Update citation boundaries and hand off

1. In a ticket, update `CITE.md` (`qrispy:cite`) with what is quotable (including maturity/condition qualifiers), what is prohibited (including unobtained/403 items and unverified rumors), and what remains unverified.
2. Hand over one reviewable slice at a time (`qrispy:anti-slop` rule 5), summarizing the verified findings, verification PASS counts, and any unobtained sources for the user's decision.
