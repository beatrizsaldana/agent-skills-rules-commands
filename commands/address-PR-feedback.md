# Address PR Feedback

Analyze all open pull requests in `agora-data-tools` that are authored by me and currently have changes requested, and create one structured action-plan document per eligible PR so I can review, edit, and approve the plan before any code changes are made or anything is posted to GitHub or Jira.

## Strict Safety Rules

- **Read-only on GitHub and git.** Do NOT post comments or replies, submit reviews, push commits, or modify anything in git or on GitHub.
- **Read-only on Jira.** Do NOT create, update, or comment on Jira tickets. Only read linked Jira issues for context and draft follow-up tickets in the output document.
- Only read PR metadata, diffs, checks, and review comments (e.g., via `gh pr list`, `gh pr view`, `gh pr diff`, `gh api`) and read Jira tickets via the Atlassian MCP tools.
- I will review and edit each plan before asking you to execute code changes, post replies, or create follow-up Jira tickets.

## Step 1: Identify Eligible Open PRs

1. Determine my GitHub username dynamically via `gh api user --jq .login`.
2. Fetch all open PRs in the repository (including author, draft status, review decision, reviews, review comments, issue comments, commits, mergeable state, and status checks).
3. Include a PR **only** if it meets **all** of the following criteria:
   - **Authored by me** (`author.login == <my_login>`)
   - **Currently in "changes requested" state** (`reviewDecision == "CHANGES_REQUESTED"`, or has an active `CHANGES_REQUESTED` review)
   - **Not approved** (`reviewDecision != "APPROVED"`, and no active human `APPROVED` review)
   - **Not a draft PR** (`isDraft == false`)

### Step 1b: Exclude PRs already waiting on re-review

A `CHANGES_REQUESTED` review stays active until the reviewer submits a new review, even after the author has replied and pushed fixes. Exclude the PR when either check below is true.

1. **Pending re-review request:** A reviewer who submitted a `CHANGES_REQUESTED` review is in the PR's pending review requests (`reviewRequests`), and that request was created after the reviewer's last `CHANGES_REQUESTED` review. Get the request time from the `ReviewRequestedEvent` in the PR timeline (GraphQL `timelineItems`, `itemTypes: [REVIEW_REQUESTED_EVENT, PULL_REQUEST_REVIEW]`). Compare it with the review's `submittedAt`.
2. **No open threads:** Every review thread from the changes-requested review is resolved, outdated, or closed by the author's reply. A thread is open only when all of these are true:
   - `isResolved == false`
   - `isOutdated == false`
   - The last comment in the thread is from the reviewer, not the author.

Report excluded PRs in the Step 6 summary with the reason, for example "awaiting re-review from `<login>` since `<timestamp>`". Do not write a plan document or run the independent review for them.

### Step 1c: Scope the plan to open threads

For PRs that remain eligible, list threads that are already handled (resolved, outdated, or answered by the author) in the Step 3 triage table as `Already addressed`. Draft plans and replies only for open threads. Do not re-open a handled thread or propose new code changes for it.

## Step 2: Gather Full Context

For each eligible PR:

1. Read the PR title, description, commit history, branch/mergeability state, and CI check results.
2. Identify any associated Jira ticket(s) from the branch name, PR title, PR description, or comments, and read those Jira issues (description, acceptance criteria, comments, and relevant linked issues) to understand the exact scope of the work.
3. Read the full PR diff and inspect the surrounding code in the repository so you thoroughly understand the implementation and its tradeoffs.
4. Collect **all** review comments on the PR — both **peer (human)** and **agent/bot** review comments (including inline review threads, top-level review summaries, and relevant PR conversation comments).

## Step 3: Triage Every PR Comment

Go through **every** peer and agent review comment and classify it into one of three categories. Be selective — only plan code changes for feedback that truly needs to be addressed:

1. **Address with code** — The comment identifies a real bug, correctness/data-integrity issue, missing requirement from the Jira ticket, meaningful maintainability/readability improvement, or valid test gap.
   - Provide a clear, concise implementation plan (files/lines to change, what to change, and how to verify).
2. **Do not address (reply only)** — The comment is unnecessary, stylistic nitpicking that doesn't improve clarity, based on a misunderstanding, or would add unwarranted complexity.
   - Do not plan a code change.
   - Draft a polite, concise, collaborative PR comment reply explaining why it is best not to address the suggestion.
3. **Out of scope (follow-up Jira ticket + reply)** — The comment makes a valid suggestion, but it falls outside the scope of the current Jira ticket and PR.
   - Draft a follow-up **Jira ticket** (summary, issue type, description, acceptance criteria, and link to the current ticket/PR).
   - Draft a polite, concise **PR comment reply** explaining that this is out of scope for the current PR and proposing to track it in the follow-up Jira ticket.

## Step 4: Conduct Your Own Code Review

After triaging every PR comment, perform your own independent review of the PR diff and surrounding code:

- Highlight any additional bugs, edge cases, data-integrity risks, missing tests, or meaningful opportunities for improvement that reviewers did not catch.
- Keep suggestions practical, scoped to the PR, and clearly separated from reviewer feedback.

## Step 5: Write One Document Per Eligible PR

For **each** eligible PR, create one Markdown document at `docs/PR_<number>_feedback_plan.md` (overwriting if it already exists) with the following structure:

1. **Header & instructions:** Note that **nothing has been changed in git, posted to GitHub, or written to Jira**, and explain how I can review/edit the plan and check boxes before asking you to execute.
2. **PR & Ticket Summary:**
   - PR URL, title, branch (`head` -> `base`), head commit SHA, CI status, and reviewers who requested changes.
   - Linked Jira ticket(s) with links and a brief summary of scope / acceptance criteria.
3. **Comment Triage Summary Table:** Quick overview of all comments (ID, author/bot, file/line, category: `Address with code` / `Reply only` / `Out of scope`, short summary).
4. **Comment-by-Comment Plan:** One subsection per comment (`### Comment <PR#>-1`, `<PR#>-2`, ...):
   - Metadata: Reviewer (human or agent), location (`path/to/file.py:line` or top-level), comment ID / URL, and a brief summary of the original comment.
   - Decision: `Address with code` | `Reply only` | `Out of scope (Jira + Reply)`.
   - Approval checkbox: `- [ ] Approve`
   - Depending on decision:
     - **Action plan** (for code changes)
     - **Draft PR reply** (in a Markdown blockquote `>`)
     - **Draft Jira ticket** (for out-of-scope items: Summary, Type, Description, Acceptance Criteria)
5. **Independent Code Review & Opportunities for Improvement:**
   - Numbered suggestions with file/line references, rationale, and `- [ ] Include in execution` checkboxes (or a brief note if no additional issues were found).

## Step 6: Report Back

In chat:
- Summarize the open PR triage (total open PRs found, how many qualified, and a brief list of excluded PRs with reasons).
- Link to each generated `docs/PR_<number>_feedback_plan.md` document with a short summary of comment counts by category and any notable self-review findings.
- Remind me that nothing has been committed, pushed, posted to GitHub, or created in Jira.
