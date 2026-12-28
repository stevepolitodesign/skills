---
name: generate-acceptance-tests
description: Write the tests that say when a change is done, before any code changes.
argument-hint: "[change, spec path or issue]"
disable-model-invocation: true
---

Before changing any code, write the tests that tell us this is done: $ARGUMENTS

Test real flows from the outside, so any good solution passes. Focus on what could
look fine and still be wrong. Keep the set small, because I'll read every one.

Show me which fail today and why, then stop so I can review them. Don't
make them pass, even if a hook sends you back.
