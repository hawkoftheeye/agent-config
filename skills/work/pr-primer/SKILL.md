---
name: pr-primer
description: Produce a reviewer's primer for a single Azure DevOps pull request, covering what the change is for, how it is built, where to start reading and how to review it. Use when the user gives an ADO PR number or URL and wants to understand it, get oriented, get a walkthrough or summary, or prepare before (or understand after) a code review. Read-only; it does not review the code or post comments.
---

# PR primer

Write a primer for one Azure DevOps pull request. It gives the reader a solid mental model of the change before they open the diff: why it exists, what it does, how the pieces fit together, and the most efficient order to read it in.

This is **not a code review**. Do not hunt for bugs, grade quality, or produce findings. If something looks important while you read (a risky area, a surprising design choice, a gap between intent and implementation), put it in "Review focus" as a place to look, not as a verdict. The user runs `/review-pr` separately when they want a review.

Read-only throughout: never comment on, vote on, or change the PR or its work items, and never check out the PR branch over the user's working tree.

## Input

A single PR, as a number (`9812`), `PR 9812`, or a full ADO PR URL. If none is given, ask for one.

Repository: take it from the URL if one was given (the segment after `_git/`). Otherwise use the repository name from `git remote get-url origin` in the current directory (for example `.../_git/Portal` → `Portal`). Ask only if neither works.

## Gather context

Do these in parallel where possible.

1. **PR metadata**: `mcp__ado-mcp__get_pull_request`. Title, description, author, source and target branches, status, reviewers.
2. **Intent sources**: `mcp__ado-mcp__get_pull_request_work_items`, then `mcp__ado-mcp__get_work_item` for each linked item and for its parent user story or feature if the linked item is a task. Acceptance criteria and the story description are the best evidence of intent.
3. **Discussion**: `mcp__ado-mcp__get_pull_request_comments`. Earlier review rounds often explain why the code looks the way it does. Note anything already raised and resolved so the reader doesn't re-litigate it.
4. **Changed files**: `mcp__ado-mcp__get_pull_request_changed_files`.
5. **Project context**: if the repository's `CLAUDE.md` lists an active implementation plan or doc for the ticket number (for example `docs/Implementation Plans/<ticket> - ...md`), read it. Also check `docs/` for a `<ticket>-pr.md` or similar.

### Getting the diff

Prefer local git when the source branch is available, because it is much cheaper than per-file calls:

```bash
git fetch origin <source-branch> <target-branch>
git diff --stat origin/<target-branch>...origin/<source-branch>
git diff origin/<target-branch>...origin/<source-branch> -- <path>
git log --oneline origin/<target-branch>..origin/<source-branch>
```

The three-dot diff matches what ADO shows (changes since the merge base). The commit log helps show how the work evolved.

If fetching fails, fall back to `mcp__ado-mcp__get_pull_request_file_diff` per file, and `mcp__ado-mcp__get_pull_request_file_content` when you need the whole file to understand a change.

For large PRs, triage before reading. Skim generated and mechanical files (designer files, lock files, `components.d.ts`, snapshots, migrations-only renames, bulk formatting) without reading them line by line, and spend the effort on the files that carry behaviour. Read enough surrounding code (callers, interfaces, DI registration, consumers) in the local checkout to explain how the change connects to the rest of the system. Your local checkout may differ from the PR's target branch; treat it as a guide and say so if it matters.

## Write the primer

Write the primer in Markdown, in this structure. Leave out a section only if it has nothing to say, and say so in one line rather than padding it.

```markdown
# PR <number>: <title>

**Author:** <name> · **Branch:** `<source>` → `<target>` · **Work items:** <id - title, ...> · **Status:** <active/draft/completed>
**Size:** <n> files, +<added>/-<removed> (<n> files are generated or mechanical)

## TL;DR
Two or three sentences: the problem, the approach, and what is different once this merges.

## Why: developer intent
- The problem or requirement, citing the work item and acceptance criteria.
- What the author is trying to achieve and any constraints they were working within.
- Where the stated intent (PR description, work item) and the actual diff diverge, or where the diff
  covers more or less than the ticket. Say this plainly; it is the most useful thing for a reviewer to know.

## What changed
Group by behaviour or component, not by file. For each group: what it does now, what it did before,
and the key types or functions involved (`path/to/File.cs` - `TypeName.Method`).

## How it fits together
The flow through the change end to end: entry point → through the layers → persistence, side effects
or UI. Use a short numbered flow or a small mermaid `sequenceDiagram`/`flowchart` when the change crosses
three or more components. Name the main new or changed types and how they relate.

## Where to start reviewing
A numbered reading order. For each step: the file (with line range when useful), why read it at this point,
and what to keep in mind. Usually:
1. The contract or core idea: the new type, interface, message, schema, prompt or model change that the rest depends on.
2. The main logic that implements it.
3. Wiring: DI registration, controllers, consumers, routes, config.
4. Tests: what they prove, and as a quick way to see intended behaviour.
5. Peripheral changes last.

## Review focus
Where a reviewer's attention pays off most, as places to look, not conclusions. Consider:
- Logic that is subtle, non-obvious or carries most of the risk.
- Cross-cutting concerns this change touches (data access and migrations, service bus message
  compatibility, auth and organisation scoping, AI pipeline and token logging, PII in logs or analytics,
  config that must also go into deployment templates, public API shape).
- Behaviour that is not covered by the tests in the PR.
- Decisions the author made that a reviewer may want to question.

## Safe to skim
Files that are generated, mechanical or trivially correct, with a one-line reason each.

## Prior discussion
Points already raised in PR threads and how they were resolved, so the reader doesn't repeat them.
Omit if there are no comments.

## Questions for the author
Only genuine open questions where intent can't be worked out from the code, ticket or discussion.
```

## Style

- The reader is an experienced engineer. Be concise and technical, and don't explain basic concepts, unless asked in a follow-up.
- Be concrete. Name files, types and methods, and use `path:line` references where they help navigation.
- Separate fact from inference. When you infer intent that isn't stated anywhere, mark it ("Appears to...", "Inferred:").
- Don't paste large chunks of the diff. Quote a few lines only where they are the clearest way to explain something.
- Follow the repository's own writing rules from `CLAUDE.md` (for example, terminology or naming constraints for product features or AI assistants).
- Don't copy service user data or other personal data from the PR, test fixtures or work items into the primer.

## Output

Print the primer in the conversation. Also write it to `docs/<pr-number>-primer.md` in the repository root unless the user asks for chat-only output, and give the path. Don't commit it.

Offer to persist a record of this run in the user's Obsidian vault, on an optional basis.

End by offering, in one line, to run a full review (`/review-pr`) or to go deeper on any section.
