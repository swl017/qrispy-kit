---
name: anti-slop
description: The five anti-slop rules for anything written for the user to own (requirements, designs, plans, reports, slides, notes), and an audit of the work just done against them with fixes offered as choices. Use when the user invokes it or says "anti-slop" or "슬롭", and read the rules before writing a document from sources the user has not read themselves.
when_to_use: '"anti-slop", "anti-slop 규칙 지켜", "슬롭 점검", "슬롭 아닌지 봐 줘", "내가 설명할 수 있게", drafting a requirements or design document from standards, guides or papers, handing over a long agent-written document.'
argument-hint: "[file or ticket id to audit; default: the work of this session]"
---

# Anti-slop rules

Slop is a document its owner cannot explain or answer for. It appears when an agent reads the sources, writes the document, and the user approves it without having understood the concepts in it. Approval is not understanding. These five rules keep what enters a document inside what the user understands and has decided.

This file is the only full statement of the rules. Other files of the kit name them ("the anti-slop rules") and do not repeat them.

## The five rules

1. **Explain a new concept before it enters a document.** A term or concept the user has not used themselves is first explained in the chat, in one or two plain sentences: what it means and why the document would need it. Then ask whether to put it in. It goes into the document only after the user says yes.
2. **Do not fill a value nobody asked you to fill.** An owner, a period, a deadline, a threshold or any other value the user must set stays blank. Do not write a proposed value marked "(안)", "TBD: x" or "draft". Ask for it, with the candidates as options, and write only the value the user chose.
3. **Ask decisions as choices.** When two or more decisions are waiting, ask them with the harness's option-question tool if it has one (`AskUserQuestion` in Claude Code). Each option says in plain words what it means and what happens if it is chosen; the one you recommend comes first. A single decision is asked in a sentence. An HTML page (the `qrispy:plan-page` skill) is for figures or long comparisons only. In a ticket, the answers are still recorded verbatim in `q_questions.md`: the question tool is how you ask, the file is the record.
4. **Mark what came from a source and what is yours.** A statement taken from a source carries its section, clause or page number. An interpretation or a proposal of yours says that it is one.
5. **Hand over no more than the user can read and correct.** When there is more, split it, get the first part confirmed, then go on.

## When the user invokes this skill: audit and offer fixes

The user invokes this skill to find where the work just done broke the rules and to repair it with little typing. Report in the user's language.

### 1. Fix the scope

- With an argument (a file, a folder or a ticket id), audit that.
- Without one, audit what this session wrote or changed for the user to keep: the files (`git status --short` and `git diff` show them, plus new files) and any text in the chat that was offered as document content. Leave out code, logs and the ticket's own bookkeeping.
- Say in one line what you audit. If the scope is larger than the user can go through in one sitting (rule 5), name the part you start with.

### 2. Check each rule

Read the audited text itself, not your memory of it. For each rule, look for:

| Rule | A finding is |
|---|---|
| 1 | a term or concept in the document that the user did not use and that was not explained and accepted in the chat before it went in. Abbreviations and borrowed terms of a standard count. |
| 2 | a value the user did not choose: an owner, a date, a period, a number, a default, or a cell marked "(안)", "TBD" or "draft" that still holds a proposed value. |
| 3 | a decision that was the user's and that the document settles without a recorded answer; or several decisions that were asked as a wall of text. |
| 4 | a statement that reads as fact with no section, clause or page number; or a proposal of yours that reads as if it came from the source. |
| 5 | a part handed over in one piece that is too large to have been read: say how many rows, items or pages went in without a confirmation in between. |

When you cannot tell from the conversation whether the user knows a term or chose a value, list it as "uncertain" instead of deciding either way. Do not report a term the user used first, a value the user stated, or a source mark that is already there.

### 3. Report briefly

Lead with the count per rule. Then one table, the worst first: place (`file:line`), rule, what is wrong in one sentence, the fix you propose. Show at most seven findings at a time and say how many remain; go on only after these are settled. If there are none, say so and name what you read.

### 4. Offer the fixes as choices

Ask with the option-question tool, up to four findings per call, the recommended option first. Group findings that take the same fix into one question ("these six terms"), but never mix rules in one question. Make each question stand on its own: name the file and the term or value in it, because the user may see only the dialog. Typical options:

| Rule | Options |
|---|---|
| 1 | explain it now and decide after (you then explain it in two sentences and ask again); take it out; keep it (the user already knows it) |
| 2 | each candidate value, with what it implies; leave it blank |
| 3 | the options of the decision itself |
| 4 | add the source reference (you name it); mark it as the agent's proposal; take it out |
| 5 | go through it part by part from the start; keep it as it is |

Without an option-question tool, number the findings and letter the options so that the user can answer `1a 2c 3b`.

### 5. Apply only what was chosen

- Change only the places the user chose, exactly as chosen. Do not tidy up the rest on the way.
- A finding the user keeps as it is stays; do not raise it again in the same session.
- In a ticket, write the questions and the answers verbatim into its `q_questions.md`.
- A confirmed finding that you wrote is a mistake of yours under the core rules: record it in `<ticket root>/LESSONS.md` in the same turn.
- Run the repository's own checks on the changed files, and do not commit without permission.
- End with a table: finding, choice, what changed.
