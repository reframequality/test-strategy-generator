# Test Strategy Generator

A prompt and an agent skill that help an AI draft a risk-led test strategy or test approach. It
works for a single feature on one team and for an enterprise programme with several suppliers,
integrations and a data migration, such as a telecoms BSS transformation.

Ask an AI for a test strategy without context and you get a document that would fit any project:
every test type listed, a test pyramid with made-up percentages, a pass rate as the release gate,
and confident names, dates and tools nobody gave it. This kit is built to stop that. It makes the
AI:

- **start from the decision** the testing has to support, who makes it, and the business
  objectives behind it, then **commit to a few explicit choices**, each with what it costs and
  what it rules out;
- **find out what material you have first** (earlier strategies and reviewers' comments on them,
  designs, interface specs, incident and defect history and so on), reuse your house structure,
  and act on every past review comment before drafting;
- **ask for the facts only your organisation knows** (what failure costs you, your obligations,
  your owners, environments and dates) and mark anything unanswered as `UNKNOWN` instead of
  guessing;
- **rate risk before setting depth**, area by area, with the reasons written down, so effort goes
  where failure would hurt most;
- **name every exclusion with its reason**, so a gap reads as a choice, not an oversight;
- **write exit criteria as evidence for a named decision owner**, never as a pass percentage, a
  score or a traffic light;
- **scale the document to the work**: Brief for a feature, Standard for a product or release,
  Programme for multi-team, multi-vendor or migration delivery, with a one-page decision
  summary on top of Standard and Programme strategies for readers such as a steering board.

The output is a draft for a person to review and approve. It does not write test cases.

## What's here

| File | Use it when |
|---|---|
| [`test-strategy-prompt.md`](test-strategy-prompt.md) | You are using a chat AI (Claude, ChatGPT, Copilot, Gemini, a local model). Copy, fill in, send. |
| [`skills/test-strategy/SKILL.md`](skills/test-strategy/SKILL.md) | You use an AI coding agent or assistant that supports agent skills. Fuller method, including the programme sections and domain lenses. |

## Using the prompt

1. Open `test-strategy-prompt.md` and copy everything below the line.
2. Fill in what you know under **About this work**. Leave blanks where you do not know.
3. Attach or paste your material: spec, epics, architecture, statement of work, interface list.
4. Answer the AI's questions, check the risk map it shows you, then let it write the strategy.

## Installing the skill

The skill is a single `SKILL.md` file in the open agent skills format. Copy the
`skills/test-strategy` folder to wherever your tool loads skills from, for example:

- Claude Code: `~/.claude/skills/test-strategy/` for all projects, or `.claude/skills/test-strategy/`
  inside one repository.
- Other agents that read the format: their skills folder (often `.agents/skills/` or similar;
  check your tool's documentation).

Then ask for what you want: "Draft a test approach for the new refunds flow", "We are replacing
our billing platform; draft a programme test strategy from these documents", or "What testing
does this change need?".

The skill uses no particular tool. If your agent can read your repository, tickets or wiki, it
will use them to fill in context, and it will offer to publish the result there. It publishes
only when you say so, and it adds rather than overwrites.

## Making it yours

Both files are plain text. Common changes:

- add your organisation's severity definitions, document template or risk categories;
- add a domain lens for your industry next to the BSS, payments, regulated-data, e-commerce
  and AI-feature ones in the skill;
- name your standard tools and environments so the AI can use them instead of marking them
  unknown.

## Limits

- It drafts. A person who owns the outcome reviews and approves.
- It is only as good as the context you give it. Thin input gives a thin strategy with a long
  list of open questions, which is the honest result.
- Public standards it names (WCAG, OWASP ASVS, ISO/IEC 25010 and others) are named with a
  version for you to confirm; check they are current for your use.

## Licence

MIT. See [LICENSE](LICENSE).
