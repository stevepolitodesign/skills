---
name: suggest-workflow
description: Suggest a dynamic workflow, and run it only on a yes. Start this yourself, at any point in a session and before doing the work, when the user asks for something with many good answers that will be hard to change or that other people will see, like naming part of the domain or designing a page, even if they already have a shortlist. Also when nobody knows the cause of a problem, like a failure that comes and goes or fixes that didn't work. Not for small or private choices, work that's already decided, errors that point to their cause, a decision or problem you already asked about, or unattended runs. Needs the Workflow tool, so without it, don't start this.
argument-hint: "[decision or problem]"
---

Suggest a dynamic workflow for this, and run it only if I say yes: $ARGUMENTS

Do the work the normal way, without mentioning workflows, if any of these is true:

- You don't have the `Workflow` tool. Don't change the setting that turns it on.
- The prompt says nobody is around to answer.
- You already asked me about this decision or problem, and this isn't my answer. A new one gets its own ask, even after a no.
- It's a small choice, it's already decided, or the cause is already clear.

Otherwise, pick the pattern that fits:

- **Generate-and-filter** when there are many good answers and no options yet. Agents come up with options from different angles, then others score them against the criteria and keep the best few.
- **Tournament** when I have a shortlist. Agents compare the options in pairs against the criteria until one is left.
- **Competing theories** when the cause is unknown. Agents each form a theory from separate evidence, then others try to disprove each one.

Read what you need to make the suggestion specific, but don't edit anything, answer the question or start the workflow yet. Keep it short, and tell me:

- the pattern, by name, and what the agents would do
- roughly how many agents, and that it costs more tokens than one pass
- for many good answers, the 3 to 5 criteria for judging, so I can change them
- for an unknown cause, at least two places in this project the agents would look

End with one yes or no question: should you run it?

If I say yes, call the `Workflow` tool, with any changes I asked for in the script. If I say no, do the work in one pass.
