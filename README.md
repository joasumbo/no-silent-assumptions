# no-silent-assumptions

A Claude Code skill with four working rules that keep coding sessions honest: no quiet
guesses, no extra code, no unrelated changes, no unverified "done".

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## What it does

It applies to any coding task (writing, editing, refactoring, fixing) and makes Claude
follow four rules:

1. **Say the assumption, or ask.** When the request leaves a choice open that matters,
   Claude asks, or picks and tells you what it picked. It also reads code instead of
   assuming what a function or file looks like.
2. **Write the least code that does the job.** No unrequested options, layers, abstractions
   or "in case" handling. Extras are offered in one line, not built.
3. **Change only what the task needs.** Unrelated code, formatting and comments stay as
   they were. Problems noticed elsewhere are reported, not fixed, unless trivial.
4. **Done means verified.** Every "works" or "fixed" comes with the command and output that
   show it, and a plain list of what was not checked.

Each rule has its reason, a short bad and good example, and a way for Claude to check
itself. A six-line check runs before any reply that delivers code.

## Why

The usual ways a coding session goes wrong are not about skill:

- A column gets created with the wrong time zone because the choice was never mentioned.
- A one-function request comes back as a strategy pattern with four options.
- A two-line fix arrives inside a 300-line diff because the whole file was reformatted.
- "Fixed" turns out to mean "I edited it and it looked right".

Each costs review time and trust. These rules target exactly those failures, and each comes
with a concrete self-check, so they hold up in long sessions instead of fading after the
first few replies.

## Install

```bash
git clone https://github.com/joasumbo/no-silent-assumptions ~/.claude/skills/no-silent-assumptions
```

On Windows:

```powershell
git clone https://github.com/joasumbo/no-silent-assumptions "$env:USERPROFILE\.claude\skills\no-silent-assumptions"
```

Claude Code picks it up in the next session.

## Usage

It loads on ordinary coding requests, so you do not need special phrasing:

- "Add a created_at column to orders."
- "Fix the pagination bug on the users page."
- "Refactor this module to use the new client."

The difference shows in the replies. Instead of:

```
Fixed the date parsing bug. The function now handles all formats correctly.
```

you get:

```
Fixed: parse_date now accepts "2026-03-05T10:00" (the format from the bug report).

Ran: pytest tests/test_dates.py, 14 passed, including a new test for that format.
Before the fix the new test failed with ValueError, as in the report.

Not checked: the CSV import that calls parse_date end to end; I have no sample file.
```

Your own instructions take priority. "Refactor freely" widens the scope of rule 3, and
"don't ask, just pick" turns rule 1 into "pick and state". Rule 4 does not relax: if you ask
Claude not to run anything, the work is reported as unverified instead of done.

## What's inside

```
no-silent-assumptions/
  SKILL.md                  the four rules and the pre-reply check
  references/examples.md    longer cases, including borderline calls
  LICENSE                   MIT
```

## Contributing

Issues and pull requests are welcome. Good contributions are real cases where a rule was
unclear or gave the wrong result; include the request and the reply you expected.

## License

MIT. See [LICENSE](LICENSE).
