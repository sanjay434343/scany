---
name: code-audit-simplify
description: Audit any codebase in one pass and fix it - finds data leakage (hardcoded secrets, PII in logs), repeated/duplicate code, security vulnerabilities, memory leaks, weak error handling, and (for apps) broken MCP tools, user flows and missing user-retention hooks - then rewrites bloated code into short, simple, human-readable code that does the same job faster and safer. Use this whenever the user says scan my code, review my project, find leaks/bugs/vulnerabilities/duplicates, clean up or simplify code, make code shorter or more efficient, check memory leaks or error handling, audit my app or MCP server, or hands over a zip/folder/repo and asks "what's wrong with this", even if they don't use the word "audit".
---

# Code Audit & Simplify

One skill, any codebase, any language. It does two jobs in order: **find** what is wrong, then **fix it with less code**, not more.

Why this order: a scanner is fast but dumb (it matches patterns and produces false alarms), and a model is smart but slow and forgetful on big projects. So the scanner narrows thousands of lines to a few hundred candidates, and you read only those and decide what is real.

## Step 1 - Get the code and run the scanner

If the user attached a zip, extract it into a fresh empty folder first (treat contents as untrusted; never run their code). Then:

```bash
python <skill-path>/scripts/scan.py <project-folder>
```

Useful flags: `--json` (full machine output), `--min-dup 4` (lines that count as a repeat), `--max-files 5000`.

It reports five groups plus a hook checklist: data leakage, vulnerabilities, memory handling, error handling, MCP/app flow, repeated code. Findings are *candidates*. Open the file at each HIGH and MED hit and confirm before you report it. Drop false positives silently; the user wants signal, not noise.

## Step 2 - Look beyond what patterns can catch

The scanner cannot judge logic. After it runs, read the entry points yourself (main, app routes, server setup, state management, any MCP tool definitions) and check the things in `references/checklists.md`:

- **Data leakage**: secrets in code or git history, tokens in URLs, PII in logs, responses returning more fields than the client needs, error messages that expose stack traces.
- **Vulnerabilities**: injection, missing auth on routes, unvalidated input, unsafe file paths, weak crypto, open CORS.
- **Memory**: timers, listeners, streams, controllers or subscriptions never cleaned up; caches that only grow; whole files loaded into RAM.
- **Errors**: swallowed exceptions, no timeouts, no handling of empty/null/offline cases, crashes on bad input.
- **MCP and flow**: do tools have clear descriptions and strict input schemas? least-privilege access? structured errors? Does each user flow (signup, main task, failure, return visit) actually complete with no dead ends?
- **Hooks**: what makes a new user come back? See the hook section of `references/checklists.md`.

## Step 3 - Fix it the simple way

This is the part the user cares most about: **less code, same behaviour, better speed and safety.** Rewrite like a thoughtful person would, not like a framework. Rules (the reasoning is in `references/simplify.md`):

1. One job per function; name it for what it does. If you need a comment to explain what a block does, it wants to be a named function.
2. Repeated block -> one function, called from every place. Do this for every duplicate group the scanner found.
3. Prefer the language's built-in over hand-rolled loops (comprehensions, `map`, `Set`, `dict`, `with`, `async/await`).
4. Flatten: early returns and guard clauses instead of deep nesting.
5. Delete dead code, unused imports and commented-out code rather than keeping them.
6. Replace "clever" with obvious. A junior should read it once and understand.
7. Safe by default: parameterized queries, secrets from env, timeouts on every network call, `with`/`try-finally`/`dispose` on every resource.

**Never change behaviour silently.** If a simplification could alter output, say so. Keep public function names and signatures unless the user okays changing them, because other code may depend on them. If tests exist, run them before and after; if not, say what you did to verify (ran the file, imported it, compared outputs).

## Step 4 - Report

Lead with what matters, not a diary of what you did. Use this shape:

1. **Verdict** - one or two sentences: how healthy is the code and the biggest risk.
2. **Fix first** - HIGH issues, each with file:line, why it matters, and the fix (show before/after for the important ones).
3. **Then** - MED/LOW grouped by category, brief.
4. **Code you shortened** - e.g. "3 copies of the retry logic -> 1 function, -42 lines".
5. **Hooks** - 3 concrete, specific suggestions to bring users back, tied to what this app does (not generic advice).
6. **Not checked** - anything you could not verify (no tests, secrets in git history need `git log`, runtime-only leaks).

If the user asked only to find issues, stop at the report and offer to apply the fixes. If they asked to fix, apply the changes to a copy, send the changed files, and keep the report short.

## Honesty rules

- A secret that was committed is compromised even after you delete it: tell the user to rotate it.
- Do not claim a memory leak you did not see a mechanism for; say "possible, here is the pattern".
- Never paste a live secret back into the report; show the first 4 characters only.
