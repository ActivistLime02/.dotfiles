---
name: review-pr
description: "Use when reading, writing, or addressing PR reviews."
---

# Review a PR in the team format

## Choose the task

- **Read feedback:** Fetch `gh pr view <n> --json reviews,reviewDecision,headRefOid`, inline comments (`gh api --paginate repos/<repo>/pulls/<n>/comments`), and `gh pr checks <n>`. Separate blockers, suggestions and process requests; distinguish CI at the review from CI now. No draft or post.
- **Verify feedback:** Pin base and head. Answer each point with a verdict, `path:line`, and what proves it. Check structural and process claims at their source. For regressions, run the same representative input on both revisions with pinned dependencies and an unaffected control when practical. Prefer the actual endpoint or UI; distinguish observed results, code traces, and inferences from narrower probes. If a browser or device is required but unavailable, name the missing check. Verify only the points asked about; don't fix or post.
- **Address feedback:** Verify the diagnosis and proposed fix separately. Fix and test every confirmed path within the requested findings, including sibling callers and dependent reads; keep unrelated points out. If a fix is partial, name the remaining impact and blocker. For a retry, prove the server safely handles overlapping attempts; sequential replay is not enough. For a limit, verify that valid inputs just inside and outside it behave as intended. Separate local results from pushed-head CI. For a status recap, list only open items and what each waits on. Leave product decisions and PR-state changes to the user; explain the tradeoff, and follow their decision. Before drafting an argument against feedback, verify its premises against the repo and the cited rule.
- **Write or re-review:** Follow the steps below.

## Review

1. **Pin scope.** Read `gh pr view <n>` (title, body, base/head SHAs, files, linked issues, assignees and reviews), `gh pr diff <n>`, and the inline comments. Check the PR's Why against the linked issue or ADR. For a stack, verify the base-branch chain with `gh pr list --state all --head <base-branch>`, respect the user's cutoff, and review base first, each against its own pinned base. If split from another PR, carry over only applicable feedback, not its decision. If this PR has a human `CHANGES_REQUESTED` review, use Re-review below.
2. **Check the rules and behavior.** Read the repository's contribution guidelines and PR template, including any rules for touched areas. Apply their code and process requirements. Trace changed behavior through callers, writes, reads, and relevant failure or retry paths. Check validation, authorization, races, data loss, dead code, domain terms, accessibility, live updates, and tests for new behavior.
3. **Check CI on the pinned revision.** Inspect `gh pr checks <n>`, separate suite runs, result comments and relevant inline bot alerts. Match runs to their SHA and run ID; distinguish cancelled, replaced, pending, runner-failed and assertion-failed jobs. If CI tested a synthetic merge, verify the tested SHA and compare it with its first parent. Check failures against the pinned base before blaming the PR. Report local tests, CI/E2E and preview deployment separately; a green image build doesn't prove the preview serves this SHA. Separate merge gates from code blockers.
4. **Prove the finding.** Check that the test actually reaches the behavior and would fail without the fix. When practical, run it in a detached scratch worktree, reverse only the production fix, and capture the expected failing assertion (not just a nonzero exit). Remove the worktree without touching the user's checkout. For concurrency, check persistent state and the caller's result under overlapping requests against the real datastore; label any steps that bypass HTTP.
5. **Show the draft.** Use the format below. On a stack, show one draft at a time; after verifying its submission, show the next draft in the same turn. Get a separate decision for each.

## Draft format

Open in English with `Reviewed at <short SHA>.` and a short paragraph on CI, local evidence and limits. Briefly say whether the change meets its stated need and what still stands in the way.

Use `## To fix`, `## Not blocking`, then `## Process`; omit empty sections. Give each finding a `### <number>. <title>` heading and keep numbering across sections. Start with `path:line`, the concrete failure scenario or process gap, and the evidence. Cite project rules where relevant. Distinguish observed failures, code-traced risks and coverage gaps.

Add **Fix:** with the smallest actionable change. For findings where prose leaves the author to reconstruct the implementation, show a focused, fenced `diff` against the reviewed revision. Name any affected callers or test expectations outside the snippet. Add **Test:** when behavior needs proving: name the test file and the assertion that should fail without the fix, and include a focused test snippet if it saves the author work. For a process finding, name the exact change to the PR or docs instead. Say which proposed snippets were compiled or run; label unchecked snippets as sketches. Use prose for straightforward fixes and keep small PR reviews short.

Recommend request changes for blockers and approve otherwise, naming any checks or upstream PRs still required before merge. The final line of every draft and posted review must disclose the actual model name: `Reviewed by an AI: <model name>.` If the human contributed an observation or idea used in the review, use `Reviewed by a human and an AI: <model name>.` and credit their contribution specifically; choosing a decision isn't a contribution. Include `Comment by human: "<text>"` only for text explicitly given to include or a standalone quote accompanying the posting decision. Preserve it verbatim and place it above the disclosure. Before posting, verify the disclosure with the actual model name is the last line of the review body.

## Re-review

Take the latest human `CHANGES_REQUESTED` body and inline comments as the checklist. Pin its reviewed SHA, the new head, and any later approval. Fetch without switching the user's checkout. Diff old to new; for a rebase or restack use `git range-diff` with the respective pinned bases. If the old SHA is unavailable, say so and use the merge base. Check new changes and base-merge effects, then rerun the CI and process checks.

Open with `Re-reviewed at <new SHA> (changes since <old SHA>).` Credit the prior reviewer if checking their points. Keep original numbers. Group resolved findings under `## Settled` with proof; put partly settled and still-open findings under the relevant draft headings with the exact gap. Give new findings the next unused numbers and use the same Fix/Test format for actionable items. If a new blocker keeps the PR blocked or reverses an approval, explain what changed up front. Use the same disclosure and posting rules.

## Post only after the user chooses

Show the full draft and recommend **approve**, **request changes** or **comment only**. An explicit choice (including unambiguous shorthand like `rc`) authorizes that draft on that PR and SHA, not another PR, an alert dismissal or a thread resolution. "Looks good", a question about a finding, or a request for edits isn't a decision; show any revised draft before asking again.

Before posting, verify `gh pr view <n> --json headRefOid,state` still matches the open PR and drafted SHA. If the head moved, refresh and show a new draft. Submit the shown review with `gh pr review <n> --approve|--request-changes|--comment --body-file <file>`, matching the closing line to the chosen decision and keeping findings unchanged. Read it back using `gh api --paginate --slurp repos/<repo>/pulls/<n>/reviews` and standalone `jq` (`.[][]`): match author, SHA, decision and body (account for the final newline), then confirm with its `html_url`. On read-back failure, retry the read, not the post.
