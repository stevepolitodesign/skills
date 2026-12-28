# Steve Polito's Agent Skills

[![skills.sh](https://skills.sh/b/stevepolitodesign/skills)](https://skills.sh/stevepolitodesign/skills)

A small set of skills for handing work to Claude and trusting the PR that comes
back. Most are short prompts I'd otherwise type over and over. For everything
else, I use the [built-in commands][1].

Most are based on [Rethinking Claude Code best practices][17] and
[Best practices for Claude Code][18]. The PR format comes from
[Hide your slop PR descriptions][16].

## Installation

```
npx skills@latest add stevepolitodesign/skills
```

## How to use these skills

Run [`/setup-repo`][2] once per repo. Then, for each change:

1. [`/brainstorm`][3] turns a rough idea into a spec, with the names and schema
   settled. It saves to `SPEC.md` or a GitHub issue.
2. [`/generate-acceptance-tests`][4] writes the tests that say when it's done.
   Review these closely, since the rest of the work is measured against them.
3. [`/hand-off`][5] writes the prompt for an unattended run, which ends in a PR.
   Use [`/fan-out`][6] instead to split the work across several sessions.

If you'd rather stay at the keyboard, skip step 3. Build it with Claude, then run
[`/open-pr`][7].

Unattended runs follow the same steps: build, `/verify`, a review against the
spec, `/code-review --fix`, then `/open-pr`. To change them, edit the numbered lists in
[`/hand-off`][5] and [`/fan-out`][6].

Only you can start these skills, except [`/open-pr`][7], which those runs need to
start themselves. Cloud sessions can't see skills installed on your machine, so
commit it to the repo's `.claude/skills/` or enable it in your claude.ai account.

### Understanding

Handing off the work doesn't mean handing off the understanding. Use these at any
point, on a spec, a PR or code you didn't write:

- [`/understand`][19] questions you with the [Socratic method][22] until you can
  explain it yourself.
- [`/eli5`][20] explains it in super simple terms, with an analogy.
- [`/visualize`][21] draws a flow or process as a decision table, state diagram or
  sequence diagram, using Mermaid.

## Sources

| Skill | Based on |
| --- | --- |
| [`/setup-repo`][2] | [Give Claude a bigger task][8], used nearly word for word |
| [`/brainstorm`][3] | [Brainstorm with Claude first][9] |
| [`/generate-acceptance-tests`][4] | [Write the tests first][10] |
| [`/hand-off`][5] | [Let Claude run without you][11], [Review against your spec][12], [Run your checks in a hook][13] |
| [`/fan-out`][6] | [Let one session start the others][14] |
| [`/open-pr`][7] | [Run your checks in a hook][13], [Give Claude a check to run][15], [Hide your slop PR descriptions][16] |

[1]: https://code.claude.com/docs/en/commands
[2]: setup-repo/SKILL.md
[3]: brainstorm/SKILL.md
[4]: generate-acceptance-tests/SKILL.md
[5]: hand-off/SKILL.md
[6]: fan-out/SKILL.md
[7]: open-pr/SKILL.md
[8]: https://claude.dev/blog/rethinking-claude-code-best-practices/#give-claude-a-bigger-task
[9]: https://code.claude.com/docs/en/best-practices#brainstorm-with-claude-first
[10]: https://claude.dev/blog/rethinking-claude-code-best-practices/#write-the-tests-first
[11]: https://code.claude.com/docs/en/best-practices#let-claude-run-without-you
[12]: https://code.claude.com/docs/en/best-practices#review-against-your-spec
[13]: https://claude.dev/blog/rethinking-claude-code-best-practices/#run-your-checks-in-a-hook
[14]: https://claude.dev/blog/rethinking-claude-code-best-practices/#let-one-session-start-the-others
[15]: https://code.claude.com/docs/en/best-practices#give-claude-a-check-to-run
[16]: https://simonwillison.net/2026/Nov/9/details-summary/
[17]: https://claude.dev/blog/rethinking-claude-code-best-practices/
[18]: https://code.claude.com/docs/en/best-practices
[19]: understand/SKILL.md
[20]: eli5/SKILL.md
[21]: visualize/SKILL.md
[22]: https://en.wikipedia.org/wiki/Socratic_method
