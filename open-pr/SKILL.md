---
name: open-pr
description: Open a pull request with evidence that the change works. Use whenever you open a PR.
---

Open a PR for this branch. $ARGUMENTS

First, check the branch. Commit any of your own work that's left. If we're on the default branch, or there are changes you didn't make, stop and ask me.

Then run the app and capture the change working: a video if it's a flow or anything that moves, otherwise screenshots, with before and after where that helps. If there's nothing to see, use the command and its output. Use test data only, and keep the files out of the commits.

Write the description in this shape. Keep the blank lines, or GitHub won't render the Markdown inside:

```markdown
{One or two plain sentences: what changed for the people using it, and why.}

{One screenshot, if it shows the change at a glance.}

{Closes #123, or Refs #123 if this is only part of it.}

<details>
<summary>{Your model name and effort level}</summary>

## How it was tested

{Steps, real output, and the captures.}

## Decisions

## Risk

## How to revert

</details>
```

Keep the top short enough to read at a glance. Link every issue named in the task, branch, commits or spec, including the spec itself if it's an issue. Don't guess at others.

If you couldn't test or capture something, say so in the PR. If you can't attach the captures, tell me where they are. Leave the merge to me.
