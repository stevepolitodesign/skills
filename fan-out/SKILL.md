---
name: fan-out
description: Split work into separate sessions and keep track of them.
argument-hint: "[tasks, spec path or issues]"
disable-model-invocation: true
---

Split this into separate sessions: $ARGUMENTS

For each one, give me the task, why it matters, how we'll know it's done, what it depends on, the path of each of its acceptance test files, and the full SHA of its approved commit. Run three at most at a time, and never two that touch the same files.

The acceptance tests are the ones from /generate-acceptance-tests for that task, and the approved commit holds them as I approved them. If you can't tell which they are, ask me. If they aren't committed, or have uncommitted changes, ask me to commit them before you finish that session's prompt. If a task has no acceptance tests, say so in its prompt and leave out everything else about them, including step 5.

Each session sees none of this conversation, so give it the goal, its part of the spec, and what's out of scope. List its own acceptance test files and approved commit too. It can't edit, move, delete or skip those files, but it can add or update other tests. If it gets stuck or a test looks wrong, it should push what it has and say what's blocking it. Then give it these steps, in order:

1. Build until the checks and its own acceptance tests pass.
2. Try the change yourself in the real app, with /verify if you have it. Passing tests aren't enough: it's not done until you've seen it work. If you can't run it, say so in the PR.
3. Have one fresh subagent compare the diff with the spec, skip style, and fix the gaps that hold up.
4. Run /code-review --fix once, then rerun the checks and commit.
5. Before opening any PR, even if you got stuck, run `git diff <approved commit> -- <acceptance test files>`, with both filled in, from the repo root. If any differ, leave them as they are and flag it in the PR, under "Risk" in the details: which files, what changed and why. If the diff won't run, flag that there too. A flag isn't permission to edit them.
6. Run /open-pr to open the PR. Leave the merge to me.

Before you start, check that each session will have /open-pr, the spec, and only its own task's failing tests, and that its approved commit is pushed and in the history of the branch it starts from. Check that every path you list exists in that commit too, because `git diff` says nothing about a path that doesn't. Tell me what still needs to be committed or pushed. Then wait for my go-ahead. If a session comes back without proof for a step, send it back.
