# Decision records

Short, dated records of why non-obvious decisions were made, including options that were tried and rejected.

A record states the reasoning at one point in time. Code, configuration, and the repository's `AGENTS.md` state what is current.

## When to write one

Write a record only when both are true:

- A later reader would plausibly reverse or reargue the decision.
- The reason is not visible in the code, tests, configuration, or commit message.

Otherwise put the reason in the commit message, a test name, or a comment.

## Writing a record

- Copy [`template.md`](template.md) to `NNNN-short-title.md` using the next number.
- Keep it to one page. A longer design belongs in its own document, and the record links to it.
- State each assumption so that a later reader can check it.
- A new record starts as `Proposed`. The maintainer accepts or rejects it.

## Changing a decision

Do not rewrite the decision in an accepted record. Add a new record that supersedes it, and set the old record's status to `Superseded by NNNN`.

## Listing records

The file names carry the titles. To see each record's status:

```sh
grep -m1 -H '^- Status:' docs/decisions/[0-9]*.md
```
