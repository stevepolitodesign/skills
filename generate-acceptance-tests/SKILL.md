---
name: generate-acceptance-tests
description: Write the tests that say when a change is done, before any code changes. Use only when the user or the session's prompt asks for it.
argument-hint: "[change, spec path or issue]"
---

Before changing any code, write the tests that tell us this is done: $ARGUMENTS

Test real flows from the outside, so any good solution passes. Focus on what could look fine and still be wrong. Keep the set small, because I'll read every one.

Run the project's linter, if it has one, on just the test files you added or changed, and fix what it finds.

Show me which fail today and why, then stop so I can review them. Don't make them pass, even if a hook sends you back.

If another session started this one, commit and push the tests to your branch, then give me the full SHA.
