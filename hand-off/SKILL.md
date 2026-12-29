---
name: hand-off
description: Write the prompt for an unattended run. Use only when the user asks for it.
argument-hint: "[task, spec path or issue]"
---

Write the prompt for an unattended run of this: $ARGUMENTS

First, find this task's acceptance tests, the ones from /generate-acceptance-tests, and the approved commit, which holds them as I approved them. If you can't tell which they are, ask me. Don't finish the prompt until all of these are true:

- The tests are committed, with no uncommitted changes. If not, ask me to commit them.
- The approved commit is pushed and in the history of the branch the run starts from. If not, tell me what to push or which branch to use.
- Every path you list exists in the approved commit. `git diff` says nothing about a path that doesn't.

If the task has no acceptance tests, say so in the prompt and leave out everything else about them, including step 5.

The new session sees none of this conversation. Tell it:

- the goal, why it matters, and what's out of scope
- where the spec is. If it's a GitHub issue, link it and copy its text into the prompt too
- what it may touch
- the path of each acceptance test file and the full SHA of the approved commit. It can't edit, move, delete or skip those files, but it can add or update other tests
- to make small decisions itself and commit as it goes
- to push what it has and say what's blocking it if it gets stuck or a test looks wrong

Then give it these steps, in order:

1. Build until the checks and acceptance tests pass. Solve the real problem, not just the cases they cover.
2. Try the change yourself in the real app, with /verify if you have it. Passing tests aren't enough: it's not done until you've seen it work. If you can't run it, say so in the PR.
3. Have one fresh subagent compare the diff with the spec, skip style, and fix the gaps that hold up.
4. Run /code-review --fix once, then rerun the checks and commit.
5. Before opening any PR, even if you got stuck, run `git diff <approved commit> -- <acceptance test files>`, with both filled in, from the repo root. If any differ, leave them as they are and flag it in the PR, under "Risk" in the details: which files, what changed and why. If the diff won't run, flag that there too. A flag isn't permission to edit them.
6. Run /open-pr to open the PR. Leave the merge to me.

Save it to `prompt.txt`, keep that out of commits, and show it to me. If there's more than one task, save a separate prompt file for each, like `prompt-<task>.txt`, and keep them all out of commits. Tell me if `SPEC.md` still needs to be committed or pushed, and if the run won't have /open-pr.

Then help me start it from where I am, but don't start it yourself unless I asked you to:

- **Terminal:** give me the command.
- **Desktop app:** offer it as a new session I can start with a click. If you can't, tell me which environment, branch and permission mode to pick, and I'll paste the prompt.
