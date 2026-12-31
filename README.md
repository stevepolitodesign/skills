# Steve Polito's Agent Skills

[![skills.sh](https://skills.sh/b/stevepolitodesign/skills)](https://skills.sh/stevepolitodesign/skills)

A simple set of skills optimized for general-purpose software development across tech stacks. For everything else, I use the [built-in commands][1].

Most are based on [Rethinking Claude Code best practices][17] and [Best practices for Claude Code][18]. The PR format comes from [Hide your slop PR descriptions][16].

## Installation

### Claude Code

In a session:

```
/plugin install stevepolitodesign-skills --marketplace stevepolitodesign/skills
```

Or from your shell:

```bash
claude plugin install stevepolitodesign-skills --marketplace stevepolitodesign/skills
```

Either one also makes the skills available in the desktop app's local sessions. To get the latest version later:

```bash
claude plugin update stevepolitodesign-skills@stevepolitodesign
```

For cloud sessions, add `stevepolitodesign/skills` as a marketplace in your [claude.ai account][23] and turn the plugin on there. They can't see plugins installed on your machine.

If another skill has the same name, use the full one, like `/stevepolitodesign-skills:brainstorm`.

### Other agents

```bash
npx skills@latest add stevepolitodesign/skills
```

## How to use these skills

Run [`/setup-repo`][2] once per repo. Then, for each change:

1. [`/brainstorm`][3] turns a rough idea into a spec, with the names and schema settled. It saves to `SPEC.md` or a GitHub issue.
2. [`/generate-acceptance-tests`][4] writes the tests that say when it's done. Review these closely, since the rest of the work is measured against them.
3. [`/hand-off`][5] writes the prompt for an unattended run, which ends in a PR.

If you'd rather stay at the keyboard, skip step 3. Build it with Claude, then run [`/open-pr`][7].

Unattended runs follow the same steps: build, `/verify`, a review against the spec, `/code-review --fix`, a check that the acceptance tests haven't changed, then `/open-pr`. To change them, edit the numbered list in [`/hand-off`][5].

Only you can start [`/setup-repo`][2]. Claude can start the rest itself, but only starts [`/generate-acceptance-tests`][4] and [`/hand-off`][5] when you ask.

### Running several specs at once

You can run several specs from one main session. Use [`/brainstorm`][3] to write a GitHub issue for each, then ask for the tests:

> Run /generate-acceptance-tests for [issues], each in its own session.

Each session pushes its tests to its own branch, gives you the full commit SHA, and stops. Review them, then ask for the builds:

> The tests for [issues] are approved. Use /hand-off for each and start the builds in separate sessions. Don't run two that touch the same files.

Each build ends in a PR for you to merge.

In the desktop app, a session Claude starts usually waits as a card, so click it to start the session.

New sessions need these skills too. For cloud sessions, make sure they're [available there](#claude-code), or commit them to the repo's `.claude/skills/`.

### Understanding

Handing off the work doesn't mean handing off the understanding. Use these at any point, on a spec, a PR or code you didn't write:

- [`/understand`][19] questions you with the [Socratic method][22] until you can explain it yourself.
- [`/eli5`][20] explains it in super simple terms, with an analogy.
- [`/visualize`][21] draws a flow or process as a decision table, state diagram or sequence diagram, using Mermaid.

### Suggesting a workflow

Some work goes better with several agents than with one pass. Claude starts [`/suggest-workflow`][24] itself when it sees one of two signals, and runs a workflow only if you say yes:

- **Many good answers**, like naming a model or designing a page. Agents come up with options and filter them, or run a tournament if you have a shortlist.
- **Unknown cause**, like a test that fails now and then. Agents form competing theories, and others try to disprove each one.

A workflow here means Claude Code's [dynamic workflows][25], not GitHub Actions. It costs more tokens than one pass.

This skill needs **Dynamic workflows** turned on. You'll find it in `/config`. On Pro, it's off by default. When it's off, the skill stays quiet.

## Formatting

Run `npm ci` once, then `npm run format` before you commit. CI runs `npm run format:check` and fails if a file isn't formatted.

## Sources

| Skill | Based on |
| --- | --- |
| [`/setup-repo`][2] | [Give Claude a bigger task][8], used nearly word for word |
| [`/brainstorm`][3] | [Brainstorm with Claude first][9] |
| [`/generate-acceptance-tests`][4] | [Write the tests first][10] |
| [`/hand-off`][5] | [Let Claude run without you][11], [Review against your spec][12], [Run your checks in a hook][13] |
| [`/open-pr`][7] | [Run your checks in a hook][13], [Give Claude a check to run][15], [Hide your slop PR descriptions][16] |
| [`/suggest-workflow`][24] | [A harness for every task: dynamic workflows in Claude Code][26] |

[1]: https://code.claude.com/docs/en/commands
[2]: setup-repo/SKILL.md
[3]: brainstorm/SKILL.md
[4]: generate-acceptance-tests/SKILL.md
[5]: hand-off/SKILL.md
[7]: open-pr/SKILL.md
[8]: https://claude.dev/blog/rethinking-claude-code-best-practices/#give-claude-a-bigger-task
[9]: https://code.claude.com/docs/en/best-practices#brainstorm-with-claude-first
[10]: https://claude.dev/blog/rethinking-claude-code-best-practices/#write-the-tests-first
[11]: https://code.claude.com/docs/en/best-practices#let-claude-run-without-you
[12]: https://code.claude.com/docs/en/best-practices#review-against-your-spec
[13]: https://claude.dev/blog/rethinking-claude-code-best-practices/#run-your-checks-in-a-hook
[15]: https://code.claude.com/docs/en/best-practices#give-claude-a-check-to-run
[16]: https://simonwillison.net/2026/Nov/9/details-summary/
[17]: https://claude.dev/blog/rethinking-claude-code-best-practices/
[18]: https://code.claude.com/docs/en/best-practices
[19]: understand/SKILL.md
[20]: eli5/SKILL.md
[21]: visualize/SKILL.md
[22]: https://en.wikipedia.org/wiki/Socratic_method
[23]: https://claude.ai/customize/plugins
[24]: suggest-workflow/SKILL.md
[25]: https://code.claude.com/docs/en/workflows
[26]: https://claude.dev/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code/
