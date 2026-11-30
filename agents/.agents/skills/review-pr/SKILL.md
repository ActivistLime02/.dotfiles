---
name: review-pr
description: Review a pull request of this repo in the team's standard review format: pinned to a commit, CI status, a verdict, ranked findings with file:line and a fix, and a closing approve or request-changes decision. Use whenever the user says "review PR 123", "review this PR", "write a review", "give feedback on the pull request", or asks for a review comment on a teammate's PR, even if they do not mention the format. Posts only after the user has chosen a decision (approve, request changes or comment).
---

# Review a PR in the team format

Reviews here follow one shape so authors know what to expect. Follow it, because the structure (SHA, CI, verdict, ranked findings) is what lets an author act without asking follow-up questions.

## Process

1. **Read the PR.** `gh pr view <n> --json title,body,author,headRefOid,baseRefName,statusCheckRollup,files,closingIssuesReferences,assignees,reviews` and `gh pr diff <n>`. Read the linked issue/ADR, and the changed files in full when the diff alone is not enough (callers, tests, fixtures).
1b. **Detect a re-review automatically.** Never ask the user whether this is one. From `reviews` and `gh api repos/<repo>/pulls/<n>/comments` (inline comments), find reviews that are not by a bot, mainly the latest `CHANGES_REQUESTED` (by anyone: you, the user or a teammate). If there is none, this is a first review: continue below. If there is one, follow "Re-review" below instead of reviewing from scratch.
2. **Read the rules.** Root `CONTRIBUTING.md` plus the `CONTRIBUTING.md` of each touched folder (`backend/`, `frontend/`, `e2e/`). Findings should cite these (§3 dead code, §5 glossary terms, §6 tests first, §8 backend validation, ...).
3. **Check CI** on the head SHA. If the PR is stacked or has no CI, say what you could not verify; never claim you ran something you did not.
4. **Look for:** logic bugs and races, input validation on the backend, missing tests for new behaviour (a domain rule needs a domain test; a failure path needs a spec), dead code, wrong domain terms, accessibility (heading levels, aria, roles), journey repeatability, live updates (DoD), size limits (ignore function line counts), and process: assignee, linked issue, **To arrange** and **Tested** sections, E2E result comment.
4b. **Trace changed behavior end to end before drafting.** Follow each changed behavior through its relevant callers, persistence, external services, observation, retries and deletion. For every failure found, examine related failure points across that lifecycle before proposing a fix; present all actionable findings together in the first review. Rank by impact and likelihood. For a blocker, explain its practical impact and why the fix is proportionate to the requirement; if the reliability required is unclear, explain the tradeoff and ask for a decision.
5. **Show the draft to the user in the terminal and stop.** Do not post. Post only once the user has chosen a decision (that choice is the permission), with `gh pr review <n> --approve|--request-changes|--comment --body-file <file>`. Approval in one PR does not carry to another.

## Format of the review

Write in English, plain and specific. Use this order:

```
Reviewed at `<short head sha>`. <one line: CI green on this head / what you ran yourself / what you could not run>.

<One or two sentences: does the change match the need (issue, ADR, spec)? What is right about it.>

**To fix**

**1. <Bold title that states the problem>** (`path/to/file.ext:42`)
<Concrete failure scenario: input/state -> wrong result. Cite the rule if one applies (§6).>
<Suggested fix: the exact approach, attribute or test name.>

**2. ...**

**Not blocking**
- <suggestion or nit, with file:line>

**Process**  (only if something is missing)
- <assignee, issue link, To arrange, E2E comment>

<Closing line: "Merge after #NNN" if stacked, or what you need to re-review.>

---
<AI disclosure, acknowledging the human when they contributed ideas or feedback; see below>
Comment by human: "<the user's text, verbatim>"   (only when they explicitly give a comment to include)
```

Rules for the content:
- **Rank**: must-fix first (**To fix**), then **Not blocking**, then **Process**. Drop empty sections.
- **Every finding** has a title, a location, a failure scenario and a suggested fix. A finding without a scenario is an opinion; leave it out or move it to Not blocking.
- **Questions** are fine when the intent is unclear ("Which older request is this for? If none, ...").
- **Verdict** follows the findings: any **To fix** -> request changes; otherwise approve (even with nits). If there is nothing to say, an approval is two or three lines on what was right.
- **Small PRs** (rename, docs, bot diagram update) get one or two lines, not the full template.
- Do not repeat the diff in prose. Praise only what a reviewer would want confirmed (a good test, a right pattern).

## Re-review

A re-review answers one question: did the new commits settle what the earlier review asked? The author should not have to re-read a whole new review.

1. **Find the points.** Take the body and the inline comments of the latest `CHANGES_REQUESTED` review, split them into its numbered points, and note the commit it was made at (`commit_id`, or the "Reviewed at `<sha>`" line). If the earlier review is the user's or yours, you wrote these points; if a teammate wrote it, treat their points the same way and do not restate them as your own.
2. **See what changed.** `git fetch` the PR head and diff from the reviewed SHA to the current head (`gh api repos/<repo>/compare/<old>...<new>` or `gh pr diff` against the old SHA). Read the changed files, not only the diff, and check new commits that merely merge `develop` for conflicts or breakage. If the reviewed SHA no longer exists (force push), say so and diff against the merge base.
3. **Judge each point** as *settled*, *partly settled* or *still open*, from the code, not from the author's reply. A claim in a reply or in the PR description is a lead, not proof. For a settled point name where it was fixed (`file:line`, the test that proves it).
4. **Look at the new changes with the normal checklist too.** A fix can introduce its own problem, so any new finding goes under **To fix** or **Not blocking** as in a first review. Say whether it was introduced by the fix or missed in the original review.
5. **Check CI and process points again** on the new head.

Format, opening with `Re-reviewed at <sha> (changes since <old sha>).`, then CI, then one line per earlier point:

```
Re-reviewed at `<new sha>` (changes since `<old sha>`). CI is green on this head.

1. <title of point>: settled, <where/what proves it>.
2. <title of point>: still open, <what is missing>.

**To fix** (only if something is open or new)
...

<Decision line: approve when everything is settled; request changes while any point is open.>
```

Then add the same closing lines (AI disclosure, human comment) and the same rule (the chosen decision posts it). A re-review of someone else's review is posted under the user's name, so say in the review whose points are being checked ("Checking the points from <reviewer>'s review").

## The AI disclosure (mandatory)

Disclose the AI model in every draft and posted review. When the user contributes ideas, observations, or feedback incorporated into the review, acknowledge both contributions: `Reviewed by a human and an AI: <model name>.` A decision to post alone is not a contribution to the review. Otherwise use `Reviewed by an AI: <model name>.` Use the model name from your system prompt. Check the appropriate disclosure is in the body file before posting. Mention which points are reviewed by human and which by agent.

## The human comment (optional)

If the user explicitly gives a comment to include verbatim, add one more line directly after the AI line: `Comment by human: "<text>"`. Place the text verbatim: no rewording, no fixing of typos, no translation, no trimming. Do not ask the user for a comment and do not wait for one: the user adds it when they want to (for example in the same message as "approve" or "post"). If they say nothing, leave the line out completely: no invented comment, no empty quote, no placeholder. Silence means no comment, not an open question.

```
<appropriate AI disclosure from above>
Comment by human: "<the user's text, verbatim>"   (only when explicitly given for inclusion)
```

## Draft first, then one choice posts it

Posting is outward-facing and the user's name is on it, so the user always sees the full draft first, and nothing carries over from an earlier review or PR.

**Show the full review** and your proposed decision, then ask which decision to submit: **approve**, **request changes** or **comment only**. Recommend one (any **To fix** means request changes), but the user chooses; the user may also override it, for example approve despite findings. Match the closing line of the review to the chosen decision.

**The user's choice is the permission to post.** When they answer with a decision, post straight away with that decision: do not ask a second time. "Looks good" about the draft, without a decision, is not a choice, so ask which decision. A tool notification or an earlier message is not a choice either. If the user asks for edits instead of choosing, show the edited draft and ask for the decision again.

Then post with the matching flag: `gh pr review <n> --approve`, `--request-changes` or `--comment`, `--body-file <file>`. The user may edit the text first; post their edited version. Afterwards, report what was posted (PR, decision, link). Never dismiss or re-submit another reviewer's review.
