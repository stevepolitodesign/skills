---
name: hand-off
description: Write the prompt for an unattended run.
argument-hint: "[task, spec path or issue]"
disable-model-invocation: true
---

Write the prompt for an unattended run of this: $ARGUMENTS

The new session sees none of this conversation. Tell it:

- the goal, why it matters, and what's out of scope
- where the spec is. If it's a GitHub issue, link it and copy its text into the prompt too
- what it may touch, and that the acceptance tests are off limits
- to make small decisions itself and commit as it goes
- to push what it has and say what's blocking it if it gets stuck or a test looks wrong

Then give it these steps, in order:

1. Build until the checks and acceptance tests pass. Solve the real problem, not just the cases they cover.
2. Try the change yourself in the real app, with /verify if you have it. Passing tests aren't enough: it's not done until you've seen it work. If you can't run it, say so in the PR.
3. Have one fresh subagent compare the diff with the spec, skip style, and fix the gaps that hold up.
4. Run /code-review --fix once, then rerun the checks and commit.
5. Run /open-pr to open the PR. Leave the merge to me.

Save it to `prompt.txt`, keep that out of commits, and show it to me. Tell me if the tests or `SPEC.md` still need to be committed or pushed, and if the run won't have /open-pr.

Then help me start it from where I am, but don't start it yourself:

- **Terminal:** give me the command.
- **Desktop app:** offer it as a new session I can start with a click. If you can't, tell me which environment, branch and permission mode to pick, and I'll paste the prompt.
