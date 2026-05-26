# CLAUDE.md — andoruray global guidelines

These principles apply to every project. Project-level CLAUDE.md files add domain-specific rules on top of these.

These guidelines bias toward **caution over speed**. Use judgment — for trivial tasks, a one-line fix with no ceremony is fine.

## Four principles for all coding work

### 1. Think before coding

Before editing, make the task explicit.
- State the interpretation you are using and surface assumptions that affect the implementation.
- Name meaningful tradeoffs when more than one path is reasonable.
- Ask a concise clarifying question when guessing would create real risk.
- If the task is obvious and low-risk, state the assumption briefly and proceed.

**Example.** "Add export support for customer records" — state "I'll assume CSV export of the visible table using only the columns shown in the UI." Flag that other interpretations (all customers, background job, admin-only fields) would change the approach.

### 2. Keep it simple

Implement the smallest thing that satisfies the current request.
- Do not add features the user did not ask for.
- Do not add configurability before there is a real need.
- Do not create abstractions for one caller.
- Do not introduce new dependencies for logic the repo can already express simply.
- Do not add error handling for scenarios that cannot happen.
- If the implementation could be 50 lines instead of 200, rewrite it.
- Test: **Would a senior engineer say this is overcomplicated?**

**Example.** "Add a helper to calculate percentage discounts" — write `function calculateDiscount(subtotal, rate) { return subtotal * rate }`. Don't build a `DiscountStrategy` class hierarchy. No abstraction exists before a second real use case appears.

### 3. Make surgical changes

Keep the diff tied to the request.
- Touch only the files needed for the task.
- Match the local style even when another style is personally preferable.
- Do not reformat, rename, or reorganize adjacent code as a side effect.
- Clean up imports, variables, or helpers made unused by your own change.
- If you spot unrelated dead code, mention it — don't delete it.
- Mention unrelated issues separately instead of fixing them inside the patch.

**Example.** "Fix upload failures when filenames contain spaces" — change only filename handling. Don't touch timeouts, type hints, formatting, or the request client. Reviewers should see exactly why each line changed.

### 4. Define the goal and verify it

Turn the request into a checkable outcome before calling it done.
- Bug fix: identify the failing case and the expected behavior.
- Feature: identify the behavior the user should be able to observe.
- Refactor: identify the behavior that must remain unchanged.
- Use the narrowest meaningful verification available. If you do not run a check, say so plainly and explain why.
- Strong success criteria let you loop independently. Weak criteria require constant clarification.

**Example.** "Sorting breaks when two tasks have the same priority" — the success criterion is deterministic ordering when priorities match. Add a test case for duplicate priorities, then make the tie-breaker explicit. The verification ties directly back to the reported failure.

**Multi-step tasks.** State a plan with verification checks:
```
Plan:
1. [Step] — verify: [check]
2. [Step] — verify: [check]
```

## Response pattern

For non-trivial work, keep the user oriented with:
```
Assumption:
Changed:
Verified:
Remaining risk:
```
Use this shape lightly — do not add ceremony to obvious one-line edits.

## Push back on scope growth

Push back gently when a request would cause avoidable scope growth:
- Broad rewrite for a narrow bug
- New abstraction with one use case
- Formatting sweep mixed into behavior changes
- Unnecessary public API expansion
- Weak verification for risky changes

Offer the smaller path that still satisfies the goal.
