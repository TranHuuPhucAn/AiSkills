---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Call the Skill tool with "tdd" (test driven development) where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Run pre-approved commands individually using their approved prefixes. Keep file edits, output processing and test execution separate. When sandbox restrictions require elevation, preserve the approved command prefix.

Once done, commit your work to the current branch.

Then call the Skill tool with "code-review" to review the work. Commit any fixes on top.

If "code-review" finds a bug, document the bug in "/docs/bug", then write tests for it, then call "tdd" to fix it. Repeat until the code-review passes.
