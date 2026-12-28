---
name: brainstorm
description: Interview me about an idea, then write the spec.
argument-hint: "[rough idea]"
disable-model-invocation: true
---

I want to build this, but haven't thought it through: $ARGUMENTS

Interview me until you could write the spec, including what's out of scope. Push for the smallest version worth shipping.

Spend the most time on what's hardest to change later:

- **Names.** Use the words the business uses, one per concept. Call it out when two words mean the same thing, or one word means two.
- **Schema.** Read the current one first. Settle what we store, how it relates, what must always be true, and what happens to existing data.

Then write the spec, with the names and schema we agreed on. Save it to `SPEC.md` or a GitHub issue, whichever I asked for. If I didn't say, ask. Show me an issue before you create it, and check with me before replacing a `SPEC.md` for something else.
