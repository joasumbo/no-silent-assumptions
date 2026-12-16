# Worked cases

Longer cases for the situations where the four rules are hardest to apply. Each one shows
the request, the tempting move, and the better one, with the reasoning.

## Rule 1: ask, state, or just decide

### Case: "Make the search case-insensitive"

Open choices: should accents also be ignored ("Jose" matching "José")? Should it apply to
every searchable field or only the name?

Accent handling changes which records users see, so it matters. Field coverage has an
obvious default (the fields search already covers).

Better reply:

```
Done for all fields search already covers, using ILIKE. Accents still count, so
"Jose" does not match "José". Want accent-insensitive matching too? It needs the
unaccent extension.
```

### Case: "Retry failed webhook calls"

Tempting: pick 5 retries with exponential backoff and move on.

The retry count and timing decide whether a receiver gets hammered or an event is lost.
That is worth one line. But it is also reversible and there is a common default, so state
and proceed rather than block:

```
Retrying up to 5 times with backoff (1s, 2s, 4s, 8s, 16s), then marking the
delivery as failed. Change the numbers in WEBHOOK_RETRY if you want others.
```

### Case: assuming the shape of existing code

Tempting: call `user.profile.avatar_url` because that is what similar apps have.

Better: open the model. If the field is `user.avatar` or lives in another table, the guess
would have produced code that looks right and crashes at runtime.

## Rule 2: the least code

### Case: "Add a flag to skip the cache"

Tempting: a `CacheMode` enum with `DEFAULT`, `SKIP`, `REFRESH` and `READ_ONLY`, because
"we'll probably need the others".

Better: one boolean `--no-cache`. If `REFRESH` is needed later, it is a small change then,
and its shape will be known.

### Case: existing project style is heavier than needed

The codebase wraps every database call in a repository class. The task needs one new query.

Better: add a method to the existing repository, even though a bare function would be
shorter. Rule 2 is about not adding speculative structure; following the structure that is
already there is not speculative, and breaking the pattern would cost more in review than
the few extra lines.

### Case: error handling that cannot trigger

Tempting: wrap a pure function that sums integers in try/except and log any exception.

Better: no handler. Nothing in the function can raise for valid input, and the type hints
already document the input. Handling impossible errors adds noise and hides real failures
if the assumption is ever wrong.

## Rule 3: change only what is needed

### Case: the formatter

The project has Prettier configured but the file you are editing was never formatted.
Your editor would reformat the whole file on save.

Better: keep your change formatted, leave the rest. Mention: "This file isn't formatted with
the project's Prettier config; a separate formatting commit would clean it up."

### Case: a real bug next door

While fixing a null check in `save_invoice`, you see that `delete_invoice` does not check
permissions.

This is a security issue, so it must be raised clearly, but it is still outside the task.
Better: fix the null check, then at the top of the reply (not buried at the end):

```
Separate issue, not changed: delete_invoice has no permission check, so any
signed-in user can delete any invoice. I'd fix this next; want me to?
```

### Case: an unused import your change created

You removed the only call to `format_currency`, so its import is now unused.

Fine to remove: your change caused it, it is in a line range you are touching, and it
cannot change behavior.

### Case: the narrow fix does not work

Asked to fix a race condition, you find it can only be fixed by moving the write into a
transaction that spans two functions.

Better: explain before changing: "The race comes from two separate writes. A narrow fix
in one function would not close it; it needs both writes in one transaction, which touches
create_order and reserve_stock. OK to do that?"

## Rule 4: done means verified

### Case: frontend change

Tempting: "Updated the button to be disabled while saving." based on reading the JSX.

Better: run the dev server, click the button, see it disabled, and say so. If you cannot
open a browser in this environment, say: "Changed the disabled prop; I could not run the
UI here, so please click Save once to confirm."

### Case: tests pass but the bug was never reproduced

Tempting: "Fixed, all 212 tests pass."

The existing tests passed before the fix too; that is why the bug shipped. Better: add a
test that fails without the fix, show it failing, apply the fix, show it passing.

### Case: partial verification

You fixed a migration and an API endpoint. The migration ran locally; the endpoint needs a
third-party token you do not have.

Better:

```
Migration: ran against the local database, column added, 3 existing rows
backfilled (output below).
Endpoint: code updated, not run; it needs a PAYMENTS_TOKEN I don't have.
Try: curl -X POST localhost:3000/api/refund -d '{"id": 1}'
```

### Case: told not to run anything

The user says "don't run the tests, they're slow, just make the change".

Better: make the change and report it as "changed, not run, per your note". Do not call it
fixed.
