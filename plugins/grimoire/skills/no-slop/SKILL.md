---
name: no-slop
description: Use while writing or changing any code, before reporting a diff, and when auditing a codebase for junk an LLM added — wrappers, impossible guards, hidden failures, unused options, copies, comments and tests that guard nothing.
---

# No slop

Slop is code that adds nothing: remove it and nobody notices, except when it was hiding a bug. The question is never "did an AI write this?", only "what does this add?".

## Before writing
- Search the repo, the shared library and the installed packages for something that already does it. Search by behaviour and by literals, not only by name.
- Write the case that exists. No option, setting, base class or factory for a case nobody has asked for.
- Changing an approach means deleting the old one in the same change: no alias, `_old`, `_v2` or double read, unless stored data, queued jobs or an older deployed version still needs it.

## Check every added line of the diff
**Functions**
- One caller: write it in place. Zero callers: delete it.
- It only forwards its arguments: call the target directly.
- A parameter no caller varies, or the body never reads: remove it. If callers do set it and it is ignored, that is a bug.
- A query, save or request inside a loop: do it in one, if the rows can be many.
- Never fix slop with slop: no dense one-liner, no new single-use helper, no merged function full of flags.

**Failures** (this is where slop hides bugs)
- Name the exception the `try` body can raise. None: no `try`. A handler that only re-raises goes too.
- A handler that passes, only logs, or returns `[]`, `None`, `0` or the success value: can the caller tell "it broke" from "there was nothing"? If not, let it fail or say so.
- An invented default on a required value (`.get(key, 0)`, `or []`, `?? 0`, `"unknown"`) turns a renamed field into a believable wrong number. Read it strictly.
- No second strategy nobody asked for (new way, then old way, then cache).

**Guards and types**
- A check for a state the type or the only caller already rules out: remove it. If the type lies, fix the type.
- Fixed options are compared through their declared type, never as loose strings. No type exists yet: declare it.
- `any`, double casts, `!` and ignore comments: correct the type instead.

**Comments**
- Delete what restates the next line, numbers steps, draws banners, repeats the signature or tells the history of the change.

**Frontend**
- State computed from props or other state is computed in render, not synced by an effect.
- `useMemo` / `useCallback` only when something uses the stable identity or the work is heavy.
- The same fetch / loading / error block in a third place becomes one shared hook.

**Tests**
- Which production change turns this test red? None: delete it. Usual cases: it asserts what the mock returned, only "is not None", library behaviour, or a pinned constant or prompt text.

## What looks like slop and isn't
Check these before deleting:
- **Called by a framework or from outside:** routes, signal receivers, validators, tasks, fixtures, dependency injection, tool schemas, plugins, other repos, scripts people run by hand.
- **Real boundaries:** permission, tenant and security checks; parsed JSON, casts, nullable columns, array indexes; separate API and stored models; a response model that filters fields.
- **Designed resilience:** provider failover, bounded retries, counted per-item failures, best-effort cleanup.
- **Docstrings read at runtime:** routes, tools, models, enums, field descriptions.
- **Copies that change for different reasons**, or that differ on purpose (rounding, locale, time zone).
- **Built features with no caller yet:** ask, never delete. Unused is not a reason by itself.
- **Prompts:** wording is behaviour. Report it, and change it only with before/after runs.

## Auditing a codebase
1. Agree the keep list first: features, security, applied migrations, prompts.
2. Run the scanners (dead code, duplication, lint). Their hits are leads, not findings.
3. Read the code behind each lead and search every repo before calling it unused.
4. Have an independent agent try to refute each finding. Correct its size and scope, not only its verdict.
5. Report by type: places, lines removable, risk, and what improves. Bugs that slop was hiding go first.
6. Fix one block at a time. Each block shows a checked before/after of the real case, and the list comes back with its statuses.

A clean file is a valid result: don't invent findings.
