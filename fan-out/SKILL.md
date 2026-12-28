---
name: fan-out
description: Split work into separate sessions and keep track of them.
argument-hint: "[tasks, spec path or issues]"
disable-model-invocation: true
---

Split this into separate sessions: $ARGUMENTS

For each one, give me the task, why it matters, how we'll know it's done, and what it
depends on. Run three at most at a time, and never two that touch the same files.

Put these steps in every session's prompt, in order:

1. Build until the checks and acceptance tests pass. Don't edit the acceptance tests.
2. Run /verify to try the change in the real app.
3. Run /code-review --fix once, then rerun the checks and commit.
4. Run /open-pr to open the PR. Leave the merge to me.

Before you start, check that those sessions will have /open-pr, and tell me if they
won't. Then wait for my go-ahead. If a session comes back without proof for a step,
send it back.
