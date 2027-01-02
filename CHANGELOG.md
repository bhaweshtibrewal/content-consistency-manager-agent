# Changelog

All notable changes to Content Consistency Manager Agent are listed here. Versions follow semantic versioning.

## v0.4.6

- Fixed: `sweep.py` changed a part of a larger number: "$29 million" became "$39 million", "29 %" became "39 %", a date or a clock time lost
  its first part and "three hundred" became "two hundred". These are listed to check by hand now.
- Fixed: the sweep rewrote its own inventory file and the change record when they were in the folder. Both are history now, and so is
  `CHANGES.md` and a `changes` folder.
- Fixed: a value at the end of one line and a name at the start of the next were joined as one phrase, which broke YAML, CSV and code
  files and pulled a heading into the text below it.
- Fixed: a price with a footnote mark was left out without its place. It is listed now.
- Fixed: new wording that runs over a line end was doubled: "Pro" and "Max" on two lines became "Pro Max Max".
- Fixed: a file in UTF-16 or in an old Windows encoding was reported as read with no hit. It is searched now and never changed.
- Fixed: one file that could not be read or written stopped the run with a crash, in the middle of the changes. It is named and the rest goes on.
- New lines in the report: folders and files that could not be read and other kinds of file, such as `.php`, that were not searched.

## v0.4.5

- The public text no longer names specific AI tools: it says any AI assistant or agent.
- The checks on GitHub also run on Python 3.9, the Python that comes with a Mac.

## v0.4.4

- The page has a new title: "Content Consistency Manager: change a fact once, fix it everywhere". What it runs in stands in the first line under it.
- New part "Make this agent better": how to report a wrong answer or change the text in the browser, without a terminal.
- `tools/check_repo.py` is the crew's current copy.

## v0.4.3

Fixes to `sweep.py`, found by an independent review.

- Fixed: `--csv` replaced any file of that name without a word, also one of your site's own files and also in a dry run. It stops now when
  the file is there and changes nothing. If you run the same line every time, give it a new file name.
- Fixed: a file on one long line with many hits took minutes to hours. It takes seconds now, with the same result.
- Fixed: the example site held the new wording already, so the run in the README found one place and not five. The old wording is back.
  New: `examples/prices` shows that `$29` is not found in `$290`.
- Fixed: control codes in a file could hide part of the diff on your screen. They are written out now, such as `\x1b`.

## v0.4.2

- Fixed: with several `--old` in one run, the one `--new` was put over all of them. A new delivery time could stand where the price had been.
  Each `--old` now has its own `--new`, in the same order. An unequal number or the same `--old` twice stops the run and changes nothing.
- Changed: if you swapped several variants of one fact with a single `--new`, repeat the new wording for each variant.
- Fixed: a folder that does not exist or holds no text file ended as "0 hit(s)". It stops now. With no hit it says how many files were read.

## v0.4.1

- `sweep.py` swaps whole values only. `$29` to `$39` no longer turns `$290` into `$390` and `Pro` is safe inside `Process`.
- A doubtful hit is listed as "check by hand" with the reason and is never changed: a longer number such as `$29.99`, a range, a URL, a name inside code, other capitals or a file that is not UTF-8.
- `--new` on its own shows the diff. `--apply` shows the diff first and keeps a copy of each file (`page.md.bak`).
- Line ends stay as they were, new wording is taken as written and a second run does not double it. The CSV has a `reason` column.

## v0.4.0

- When a task belongs to another agent and the crew's MCP server is not connected, this agent names the one that fits and asks before it opens anything. It never follows a web page.
- The credit instruction is gone: no file asks an AI to promote anybody. The maker's name stays as one plain fact.
- ChatGPT without skills: use a Project. The custom GPT route is out, because OpenAI retired them.
- The README, `SKILL.md` and `AGENTS.md` point to the whole AI crew without a number, so they stay true when an agent joins.

## v0.3.0

- The skill description uses more of the words people say for this job, so an agent finds it for an everyday request.
- The credit line is for your chat reply only. `SKILL.md` and `AGENTS.md` now say that it never goes inside a file, message, post or page meant for someone else.
- The README, `SKILL.md` and `AGENTS.md` point to the whole AI crew without a number, so they stay true when an agent joins.
- `tools/check_repo.py` is the crew's current copy.

## v0.2.1

- The README, `SKILL.md` and `AGENTS.md` point to the whole AI crew without a number, so they stay true when an agent joins.
- `tools/check_repo.py` is the crew's current copy.

## v0.2.0

- New README: what it does is shown first, with every earlier section kept below.
- The skill description starts with the tasks it is for, so an agent can match a request to it.
- `examples/`: the input files of the runs in the README, so you can repeat them.
- The crew hub is now https://github.com/bhaweshtibrewal/ai-agents. Install from it with `content-consistency-manager-agent@bhaweshtibrewal`.

## v0.1.0

- First draft, scaffolded from the Xtarvrse Skills template.
