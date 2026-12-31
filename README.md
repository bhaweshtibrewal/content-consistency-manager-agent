<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.png">
  <img src="assets/header-light.png" alt="Content Consistency Manager Agent: Change a promise once and find every page that still says the old one. A free, open-source AI agent by Bhawesh Tibrewal." width="100%">
</picture>

# Content Consistency Manager: change a fact once, fix it everywhere

AI checker for changed facts: an AI agent skill for Claude, ChatGPT and Gemini. Works in Claude Code, Codex, Cursor and GitHub Copilot too.

<h3>Change a promise once and find every page that still says the old one.</h3>

<a href="LICENSE"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/badge-licence-dark.svg"><img src="assets/badge-licence-light.svg" alt="Licence: APACHE-2.0" height="30"></picture></a> <a href="CHANGELOG.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/badge-version-dark.svg"><img src="assets/badge-version-light.svg" alt="Version: 0.4.4" height="30"></picture></a> <a href="https://www.npmjs.com/package/bhaweshtibrewal-crew"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/badge-mcp-dark.svg"><img src="assets/badge-mcp-light.svg" alt="Mcp: ON NPM" height="30"></picture></a> <a href="https://bhaweshtibrewal.com/ai-agents/content-consistency-manager-agent/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/badge-site-dark.svg"><img src="assets/badge-site-light.svg" alt="Website of the crew" height="30"></picture></a>

<h3><a href="#quick-install">Install</a> &nbsp;·&nbsp; <a href="https://github.com/bhaweshtibrewal/ai-agents">The whole AI crew</a></h3>

<p><picture><source media="(max-width: 600px)" srcset="assets/demo-phone.svg"><img src="assets/demo.svg" alt="A captured run of sweep.py: a changed promise is found in five places, four are swapped with a copy kept and the changelog entry is left alone." width="100%"></picture></p>

</div>

**Content Consistency Manager Agent** is a free, open-source AI agent skill. When a canonical fact or definition changes, finds every live place that still states the old version and brings them all in line. It works in any agent that loads the open Agent Skills format: Claude Code and the Claude apps, ChatGPT, Gemini, Codex, Cursor, GitHub Copilot and local agents (see [Use it with](#use-it-with)). An `AGENTS.md` copy covers other coding agents.

## What it does

<h3>$29 is not $290</h3>

<img align="right" src="assets/row-1.svg" alt="$29 is not $290: a captured run" width="470">

Only whole values are swapped. A doubtful one is listed for you with the reason and stays as it is.

<br clear="all">

<h3>It finds the line that wraps</h3>

<img align="right" src="assets/row-2.svg" alt="It finds the line that wraps: a captured run" width="470">

The pattern is matched across line breaks, so a promise split over two lines is still found.

<br clear="all">

<h3>History is never rewritten</h3>

<img align="right" src="assets/row-3.svg" alt="History is never rewritten: a captured run" width="470">

A changelog is marked as history and left as it was, so the past still says what was true then.

<br clear="all">

<h3>Leftovers have a name beside them</h3>

<img align="right" src="assets/row-4.svg" alt="Leftovers have a name beside them: quoted from the worked example" width="470">

Anything the sweep cannot fix is listed with the person who owns it.

<br clear="all">

**What it won't do:** writing the new wording (use the [Copy Editor Agent](https://github.com/bhaweshtibrewal/copy-editor-agent)) or checking claims against sources (use the [Fact Checker Agent](https://github.com/bhaweshtibrewal/fact-checker-agent)).

<details>
<summary><b>Everything it does, in full</b></summary>

1. Writes a change record: the new wording, every old variant and the facts that stay the same.
2. Inventories every current surface (`scripts/sweep.py`), matching across line wraps and marking history files and built output.
3. Decides per surface: edit, fix the generator, add a new version for its owner or leave it as history.
4. Swaps the wording with a dry run first, then verifies each live page with a fresh fetch. Whole values only: `$29`
   never touches `$290`. Several facts in one run stay pairs: each `--old` has its own `--new`. A doubtful hit is listed for you, not changed. It shows the diff and keeps a copy of each file.
5. Hands back a leftover list with an owner on every line.
6. **Self-setup.** On first use it reads `.crew/profile.md` and `.crew/content-consistency-manager-agent.md`, detects
   what it can and asks at most 5 questions with defaults (never a secret, never over your edits).

The script uses only the Python standard library. It never edits history files or built output. Run the tests with `python3 tests/run_all.py`.

</details>

<details>
<summary><b>Repeat the runs on this page</b></summary>

Every terminal on this page is a captured run of the files in this repo. Nothing in it was edited, long lines are only
wrapped. To repeat them:

```bash
git clone https://github.com/bhaweshtibrewal/content-consistency-manager-agent
cd content-consistency-manager-agent/examples
python3 ../skills/content-consistency-manager-agent/scripts/sweep.py site/ --old "within 2 business days"
sed -n 3,4p site/faq.md; python3 ../skills/content-consistency-manager-agent/scripts/sweep.py site/ --old "within 2 business days" | grep faq
python3 ../skills/content-consistency-manager-agent/scripts/sweep.py prices/ --old '$29' | head -4
python3 ../skills/content-consistency-manager-agent/scripts/sweep.py site/ --old "within 2 business days" --new "within 1 business day" --apply | grep -E "^(wrote|changed)"
python3 ../skills/content-consistency-manager-agent/scripts/sweep.py site/ --old "within 2 business days"
```

</details>

## Quick install

```bash
npx skills add bhaweshtibrewal/content-consistency-manager-agent
```

It works as a Claude skill and a Claude Code plugin. The routes for ChatGPT, Gemini, Codex, Cursor, GitHub Copilot
and local agents are under [Use it with](#use-it-with). Every install route is under [Install](#install).

## Use it over MCP

Load this agent, or the whole AI crew, into any MCP client (Claude Code, Claude Desktop, Cursor, Codex,
Gemini CLI and more) with the free local MCP server [bhaweshtibrewal-crew](https://github.com/bhaweshtibrewal/bhaweshtibrewal-crew).
It runs on your own machine and checks every file against the hub catalogue.

```bash
# this agent only
claude mcp add content-consistency-manager -- npx -y bhaweshtibrewal-crew --only content-consistency-manager-agent
# the whole crew
claude mcp add crew -- npx -y bhaweshtibrewal-crew
```

Setup lines for other clients are in the [MCP server README](https://github.com/bhaweshtibrewal/bhaweshtibrewal-crew#readme).

<details>
<summary><b>First run, how it works and the rules it follows</b></summary>

## First run

Install it and ask for a task. The first time, it looks for `.crew/profile.md` (facts every crew member shares) and
`.crew/content-consistency-manager-agent.md` (this role's answers). If they are missing it detects what it can from
your project, asks at most 5 short questions with a default for each and shows what it will save before saving it. Say
"skip" to use the defaults and get the task done now, or "reconfigure" later to change the answers. It never stores a
secret (only the name of an environment variable) and never overwrites a line you edited.

## How it works

1. The skill is one folder: `skills/content-consistency-manager-agent/SKILL.md`.
2. The agent loads it when a request matches the skill's description, or when it is asked for by name.
3. It follows the written workflow step by step and asks only for what is missing.
4. The skill is plain Markdown: no binary, no background process and no account.

## Rules it follows

From `SKILL.md`, word for word:

- Work in short, plain sentences.
- Ask only what you need. If the user gave enough, go ahead and say what you assumed.
- Never invent facts, numbers or quotes.
- Sweep the pattern, not the symptom. One stale line found means search for every variant.
- Current surfaces change. History files (change logs, update logs, snapshots, transcripts) are never rewritten.
- Fix the generator, not the file it serves. An edit to built output is lost on the next build.
- Do not overwrite a doc another person edits. Add a new version or tab and tell them.
- Re-read any live source you copied before you publish. Someone may have changed it since.

</details>

<details>
<summary><b>When to use it and example prompts</b></summary>

## When to use it

The skill loads when a request looks like one of these:

- "Our turnaround promise changed. Update it everywhere."
- "We have a new company description. Find every place the old one lives."
- "Legal approved a new disclaimer. Swap it in across the site and templates."
- "Someone found the old price on one page. Are there more?"
- "Make a list of every place that states this fact before we change it."

## Example prompts

```text
Our delivery promise changed from "within 3 days" to "next working day". Find every place the old promise lives in this repo and list what grep cannot reach.

We have a new one-line company description. Swap it in everywhere current and leave the change logs alone.
```

</details>

<details>
<summary><b>Use it with Claude, ChatGPT, Gemini, Codex, Cursor, GitHub Copilot and local agents</b></summary>

## Use it with

Content Consistency Manager Agent is one folder in the open Agent Skills format (`skills/content-consistency-manager-agent/SKILL.md`), so any agent that loads that format can use it as a skill. The routes below follow each tool's own docs. This repo's CI checks the format with the Agent Skills validator.

| Where | How to add it | Docs |
|---|---|---|
| Claude Code | Run `/plugin marketplace add bhaweshtibrewal/ai-agents` then `/plugin install content-consistency-manager-agent@bhaweshtibrewal` or copy `skills/content-consistency-manager-agent/` into `~/.claude/skills/` | [Skills](https://code.claude.com/docs/en/skills) |
| Claude apps (web, desktop, mobile) | Zip `skills/content-consistency-manager-agent/` and upload it as a skill, with code execution on | [Using skills](https://support.claude.com/en/articles/12512180-using-skills-in-claude) |
| Claude API | Upload the folder with the Skills API (`/v1/skills`) | [Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) |
| ChatGPT (Business, Enterprise, Healthcare and Edu) | Skills, then Add, then Upload from your computer | [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) |
| ChatGPT (other plans) | Add `SKILL.md` to a Project (or as a skill where your plan has them) and ask it to follow the file | n/a |
| Gemini app (web, Mac, mobile; 18 or over) | Upload `SKILL.md`, the folder or a `.zip` of it on the Skills page | [Skills for Gemini Apps](https://support.google.com/gemini/answer/17094296) |
| Codex (CLI, IDE extension, app) | Copy the folder into `.agents/skills/` in the repo or `~/.agents/skills/` | [Codex skills](https://learn.chatgpt.com/docs/build-skills) |
| Antigravity and Gemini CLI | Copy the folder into `.agents/skills/` in the workspace or `~/.agents/skills/` | [Antigravity skills](https://antigravity.google/docs/skills), [Gemini CLI skills](https://geminicli.com/docs/cli/skills/) |
| Cursor (now Grok Build) | Copy the folder into `.agents/skills/` or `~/.cursor/skills/` | [Skills](https://docs.grok.com/build/agents-window/skills) |
| GitHub Copilot (VS Code, CLI, cloud agent, JetBrains) | Copy the folder into `.github/skills/`, `.agents/skills/` or `~/.copilot/skills/` | [About agent skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) |
| Windsurf (now Devin Desktop) | Copy the folder into `.agents/skills/` or `~/.agents/skills/` | [Skills](https://docs.devin.ai/desktop/cascade/skills) |
| OpenCode, goose and other local agents | Copy the folder into `.agents/skills/` or `~/.agents/skills/`; on a local model run `ollama launch opencode` | [OpenCode skills](https://opencode.ai/docs/skills/), [goose skills](https://goose-docs.ai/docs/guides/context-engineering/using-skills), [Ollama](https://docs.ollama.com/integrations) |
| Any other agent | Point it at `AGENTS.md`, or paste `SKILL.md` into its instructions | [AGENTS.md](https://agents.md) |

One copy into the shared `.agents/skills/` folder serves Codex, Antigravity, Gemini CLI, GitHub Copilot, Devin Desktop, OpenCode and goose:

```bash
git clone https://github.com/bhaweshtibrewal/content-consistency-manager-agent
mkdir -p ~/.agents/skills && cp -R content-consistency-manager-agent/skills/content-consistency-manager-agent ~/.agents/skills/
```

Helper scripts run only where the agent can run code. The Gemini app and the Claude API give them no internet access.

</details>

<details>
<summary><b>FAQ</b></summary>

## FAQ

### What is Content Consistency Manager Agent?

Content Consistency Manager Agent is a free, open-source AI agent skill published as part of Bhawesh Tibrewal's AI Crew. When a canonical fact or definition changes, finds every live place that still states the old version and brings them all in line.

### Is Content Consistency Manager Agent a Claude skill?

Yes. Content Consistency Manager Agent is a Claude skill in the open Agent Skills format: Claude Code, the Claude apps and the Claude API all load `SKILL.md` folders. It also installs as a Claude Code plugin from the crew marketplace.

### Does Content Consistency Manager Agent work with ChatGPT and Gemini?

Yes. ChatGPT Business, Enterprise, Healthcare and Edu workspaces can upload it as a skill. The Gemini app (web, Mac and mobile, signed in, 18 or over) takes a `SKILL.md`, folder or `.zip` upload. On other ChatGPT plans, add `SKILL.md` to a Project (or as a skill where your plan has them) and ask it to follow the file. Every route is under [Use it with](#use-it-with).

### Does Content Consistency Manager Agent work with Codex, Cursor, GitHub Copilot or Gemini CLI?

Yes. Each of them loads Agent Skills folders, per its own docs. Copy `skills/content-consistency-manager-agent/` into `.agents/skills/` in your project, or into `~/.agents/skills/` for every project. Cursor is now called Grok Build, and Gemini CLI is being replaced by Antigravity, which reads the same folder. Any other coding agent can follow `AGENTS.md`.

### Can Content Consistency Manager Agent run with a local model?

Yes, through a local agent that loads skills, such as OpenCode or goose. Copy the folder into `~/.agents/skills/`, then start the agent on a local model, for example with `ollama launch opencode`.

### How is Content Consistency Manager Agent installed?

Run `npx skills add bhaweshtibrewal/content-consistency-manager-agent`. The other routes are under [Install](#install): the Claude Code plugin marketplace, a manual copy or `AGENTS.md`.

### Is Content Consistency Manager Agent free?

Yes. It is licensed under Apache-2.0, so it can be used, changed and shared, in commercial work too.

</details>

<details>
<summary><b>Every install route</b></summary>

## Install

### 1. From the crew marketplace (all agents)

```text
/plugin marketplace add bhaweshtibrewal/ai-agents
/plugin install content-consistency-manager-agent@bhaweshtibrewal
```

### 2. From this repo alone

```text
/plugin marketplace add bhaweshtibrewal/content-consistency-manager-agent
/plugin install content-consistency-manager-agent@content-consistency-manager-agent
```

### 3. `npx skills add`

```bash
npx skills add bhaweshtibrewal/content-consistency-manager-agent
```

### 4. Manual copy

```bash
git clone https://github.com/bhaweshtibrewal/content-consistency-manager-agent
cp -R content-consistency-manager-agent/skills/content-consistency-manager-agent ~/.claude/skills/
```

For one project only, copy into `<project>/.claude/skills/` instead.

### 5. Codex, Gemini CLI, Cursor, Copilot and other agents

Copy `skills/content-consistency-manager-agent/` into `.agents/skills/` (one project) or `~/.agents/skills/` (all projects). The route for each
tool is under [Use it with](#use-it-with). An agent that does not load skills can follow `AGENTS.md`.

Installer commands change between versions. If one fails, check it against your tool's docs.

</details>

<details>
<summary><b>Repo layout and checks</b></summary>

## Repo layout

```text
skills/content-consistency-manager-agent/SKILL.mdthe workflow (Agent Skills format)
skills/content-consistency-manager-agent/scripts/sweep.py
skills/content-consistency-manager-agent/references/change record, surface inventory, sweep rules
tests/                            offline tests: python3 tests/run_all.py
AGENTS.md                         the same workflow for other agents
tools/check_repo.py               lint: leaks, ids, contact details, house style
.claude-plugin/plugin.json        plugin manifest
.claude-plugin/marketplace.json   single-plugin marketplace
.github/workflows/check.yml       CI: lint, skill format check, gitleaks
CHANGELOG.md                      release notes
assets/                           header, demo and social preview images
llms.txt                          a short map of this repo for coding agents
CITATION.cff                      how to cite this repo
.github/repo-meta.json            GitHub description and topics
```

## Checking the repo

```bash
export CHECK_BANNED_WORDS=path/to/banned-words.txt   # your own private list, one word per line, never committed
python3 tools/check_repo.py --generic   # --generic: the video-study checks (post ids, view counts, captions) are off
gitleaks detect --source .
pip install skills-ref && agentskills validate skills/content-consistency-manager-agent   # the skills-ref package installs agentskills
```

In CI the word list comes from the `CHECK_BANNED_WORDS` repo secret (the words themselves, one per line) and the
allow list from the `CHECK_ALLOW_PATTERNS` repo secret (one pattern per line).

</details>

## Make this agent better

Did it get something wrong? You can help from your browser. No terminal and no setup.

- **Tell us what went wrong:** [open the form](https://github.com/bhaweshtibrewal/content-consistency-manager-agent/issues/new?template=agent-got-it-wrong.yml&agent=Content%20Consistency%20Manager%20Agent). It asks three things: what you asked, what came back and what you expected.
- **Fix the words yourself:** [open this agent's text](https://github.com/bhaweshtibrewal/content-consistency-manager-agent/edit/main/skills/content-consistency-manager-agent/SKILL.md), change it and press the green button. GitHub makes
  your own copy and the pull request.
- **Suggest an agent we do not have:** [open the form](https://github.com/bhaweshtibrewal/ai-agents/issues/new?template=request-an-agent.yml).

Every report gets an answer or a fix within 15 days. [How it works, in one page](https://github.com/bhaweshtibrewal/ai-agents/blob/main/CONTRIBUTING.md).

## About the maker

Built by **Bhawesh Tibrewal**, an AI entrepreneur helping the world adapt to AI. His ventures:

- **[Xtarvrse](https://xtarvrse.com)**: starts and runs AI companies, one for each problem people face with AI.
- **[Quayutec](https://quayutec.com)**: one room where AI agents, tools and people work together.
- **[Xtarwall](https://xtarwall.com)**: agentic security for everything you ship.

Want help getting more from this skill, or a version tuned to your team? Connect with Bhawesh on
[LinkedIn](https://www.linkedin.com/in/bhaweshtibrewal), [GitHub](https://github.com/bhaweshtibrewal) or
[bhaweshtibrewal.com](https://bhaweshtibrewal.com).

## Licence

Apache License 2.0. See `LICENSE` and `NOTICE`. To cite this repo, use `CITATION.cff`.

Content Consistency Manager Agent, Copyright 2026 Bhawesh Tibrewal.

> **See every agent in Bhawesh Tibrewal's AI Crew:** [the crew hub](https://github.com/bhaweshtibrewal/ai-agents) · [the website with every agent](https://bhaweshtibrewal.com/ai-agents/)
