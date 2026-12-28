---
name: fan-out
description: Split work into separate sessions and keep track of them.
argument-hint: "[tasks, spec path or issues]"
disable-model-invocation: true
---

Split this into separate sessions: $ARGUMENTS

For each one, give me the task, why it matters, how we'll know it's done, and what it
depends on. Run three at most at a time, and never two that touch the same files.

Each session sees none of this conversation, so give it the goal, its part of the spec,
and what's out of scope. If it gets stuck or a test looks wrong, it should push what it
has and say what's blocking it. Then give it these steps, in order:

1. Build until the checks and its own acceptance tests pass. Don't edit the acceptance tests.
2. Try the change yourself in the real app, with /verify if you have it. Passing tests aren't enough: it's not done until you've seen it work. If you can't run it, say so in the PR.
3. Have one fresh subagent compare the diff with the spec, skip style, and fix the gaps that hold up.
4. Run /code-review --fix once, then rerun the checks and commit.
5. Run /open-pr to open the PR. Leave the merge to me.

Before you start, check that each session will have /open-pr, the spec, and only its own
task's failing tests. Tell me what still needs to be committed or pushed. Then wait for
my go-ahead. If a session comes back without proof for a step,
send it back.
