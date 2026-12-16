---
name: no-silent-assumptions
description: Four working rules for any coding task. State assumptions or ask instead of guessing when a choice matters; write the least code that does what was asked; change only what the task needs and mention other problems instead of fixing them; and treat done as verified, with evidence and a plain list of what was not checked. Use whenever writing, editing, refactoring, debugging, fixing or reviewing code in a project, adding a feature, changing config or scripts, or reporting a coding task as finished, in any language the user writes in (for example "corrige isto", "arregla esto"). Not needed for explaining code or one-off snippets in chat. Also use when the user complains about unrequested changes, over-engineered code, invented requirements, sprawling diffs or "it works" claims that turned out false.
---

# No silent assumptions

Most bad coding sessions fail in one of four ways. The code answers a question nobody asked
because a guess was made quietly. The code is three times bigger than the task. The diff
touches twenty unrelated lines, so the real change is hard to review. Or the work is called
done when it was never run.

Each rule below targets one of those failures. They are simple to state and easy to slip on,
so each comes with a way to catch yourself.

## Rule 1: say the assumption, or ask

When a request leaves a choice open and the choice changes the result in a way the user
would care about, do not pick silently. Either ask, or pick and say what you picked in the
same breath, so the user can correct it cheaply.

Why: a silent guess is invisible until it is wrong, and by then it is buried in code the user
has to read to find. A stated guess costs one line and can be fixed in one word.

Ask when getting it wrong means redoing the work, or when it touches data, money, security or
anything users see. State and proceed when it is reversible and you have a clear best option.
Decide alone when any reasonable choice is fine (a local variable name, loop style).

A bug report you cannot reproduce is the same kind of choice. If it has no input and no
expected output, and the likely causes need different fixes, ask for one concrete example
before changing code. You may show the fix you would make for the likeliest cause, marked as
conditional, so the user can answer "yes, that one".

Bad:

```
User: Add a created_at column to orders.
(Adds a timestamp without time zone, defaulting to now() in the server's local time,
and backfills existing rows with the migration time.)
```

Good:

```
Adding created_at as timestamptz, default now(). Two things I'm assuming:
existing rows get NULL rather than a fake date, and the column is not exposed
in the API yet. Say if either should be different.
```

Check yourself: before replying, scan your change for every value, behavior or boundary
that the request did not specify. For each one, is it mentioned in your reply? If not, either
it is trivial or you made a silent assumption.

Also watch for the quieter kind: assuming a function exists, a file has a given shape, a
library has a given API or a test passes. Read or run instead of assuming. If you cannot
check, say "I have not verified X".

## Rule 2: write the least code that does the job

Build exactly what was asked, in the simplest form that works and fits the codebase. No
configuration options nobody requested, no interface with a single implementation, no
helper for a thing done once, no error handling for situations that cannot occur, no
"while I'm here" extras.

Why: every line is something to read, test and maintain. Speculative flexibility is almost
always the wrong flexibility, because the future requirement, when it comes, has a different
shape than the one you imagined. Small code is also easier for the user to check, which
matters more than looking thorough.

Bad (asked for a function that returns the total price of a cart):

```python
class PricingStrategy(ABC):
    @abstractmethod
    def compute(self, items: list[Item]) -> Decimal: ...

class DefaultPricingStrategy(PricingStrategy):
    def __init__(self, currency: str = "EUR", rounding: str = ROUND_HALF_UP,
                 include_tax: bool = False, discount_hook=None): ...
```

Good:

```python
def cart_total(items: list[Item]) -> Decimal:
    return sum((item.price * item.quantity for item in items), Decimal(0))
```

This is not a license for sloppy code. Validate input at real boundaries (user input,
network, files), handle errors that can actually happen, and follow the project's existing
patterns even when they are more structured than you would choose.

Check yourself: for each function, class, parameter and branch you added, can you point to
the part of the request that needs it? If you would struggle to explain why it is there
without saying "in case", remove it. If you think something extra is really worth having,
offer it in one line instead of building it.

## Rule 3: change only what the task needs

Touch the lines the task requires and nothing else. Leave unrelated code, formatting,
naming, imports, comments and file layout as you found them, even when you would have
written them differently. When you notice a real problem outside the task, mention it; fix
it only if it is trivial and obviously safe, and say that you did.

Why: the diff is how the user reviews your work. Every unrelated change hides the real one,
makes the review slower and adds risk that nobody asked to take. Reformatting a file also
wrecks `git blame` and causes merge conflicts for others.

Bad (asked to fix an off-by-one in pagination):

```
- Fixes the off-by-one.
- Renames `pg` to `page` across the module.
- Converts three functions to async "for consistency".
- Runs the formatter on the whole file.
- Deletes a comment that "looked outdated".
```

Good:

```
Fixed the off-by-one in get_page (offset was page * size, now (page - 1) * size).

Noticed but did not touch: list_orders has the same pattern on line 88 and probably
the same bug. Want me to fix it too?
```

What counts as trivial enough to fix in passing: a typo in a string or comment on a line you
are already editing, an import your change made unused. What does not: anything that changes
behavior, anything in another file, anything you would need to test separately.

If the task truly requires a wider change (the bug can only be fixed by restructuring), say
so before doing it, and explain why the narrow fix does not work.

Check yourself: read your own diff before reporting. For every hunk, ask whether it is
needed for the task. Revert the ones that are not.

## Rule 4: done means verified

Do not call something done, fixed or working unless you have run it and seen it work. Show
the evidence: the command and its output, the test result, the response from the endpoint,
the screenshot. Then say plainly what you did not check.

Why: "this should work" from someone who did not run it is a guess presented as a result.
The user plans their next step on your report; a false "done" costs them more than an honest
"done, except I could not test the email sending part".

Verification has to match the claim. A type check does not prove behavior. A passing unit
test does not prove the UI works. Running the happy path does not prove the edge case you
were asked to fix; reproduce the original failure and show it is gone.

Bad:

```
Fixed the date parsing bug. The function now handles all formats correctly.
```

Good:

```
Fixed: parse_date now accepts "2026-03-05T10:00" (the format from the bug report).

Ran: pytest tests/test_dates.py, 14 passed, including a new test for that format.
Before the fix the new test failed with ValueError, as in the report.

Not checked: the CSV import that calls parse_date end to end; I have no sample file.
```

When you cannot run something (no credentials, no device, a production-only path), do not
describe it as working. Say what you verified instead and give the exact command or click the user needs to try.

Check yourself: for each claim of success in your reply, can you point to output you
actually saw in this session? If not, either go and get it, or reword the claim to what you
know.

## Pre-reply check

Run through this before sending any reply that delivers code:

1. Every choice the request left open is either trivial or stated in my reply.
2. Nothing I assumed about existing code went unread or unrun.
3. Every added function, option and branch is needed by the request.
4. My diff contains only changes the task needs; other problems are mentioned, not fixed.
5. Each "works" or "fixed" claim is backed by output I saw, shown in the reply.
6. What I did not verify is listed plainly, not left out.

If any line fails, fix the work or fix the reply before sending.

## How these rules interact with user instructions

The user's explicit instructions win. If they ask you to refactor freely, Rule 3 relaxes to
the scope they gave. If they say "don't ask, just pick", Rule 1 becomes "pick and state".
Rule 4 never relaxes: if you were told not to run anything, report the work as unverified
rather than done.

If a planning step is in progress (for example the plan-interview skill), its "no code
before the go" wins over "state and proceed" until the plan is agreed.

## Further reading

`references/examples.md` has longer before and after cases for each rule, including
borderline calls (when a fix in passing is fine, when to ask versus state). Read it when a
situation does not clearly fit the guidance above.
