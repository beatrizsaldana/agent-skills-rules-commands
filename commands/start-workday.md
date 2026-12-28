# Start Workday

Run a morning triage for `agora-data-tools`: build an accurate daily to-do list from my incomplete Jira tickets and teammates' open PRs, then run `.cursor/commands/address-PR-feedback.md` and `.cursor/commands/review-open-PRs.md` when eligible PRs exist.

## Strict Safety Rules

- **Read-only on GitHub and git.** Do NOT commit, push, post comments or replies, submit reviews, approve, request changes, or modify anything in git or on GitHub.
- **Read-only on Jira.** Do NOT create, update, transition, or comment on Jira tickets.
- Only write the local Markdown files specified by this command, `address-PR-feedback.md`, and `review-open-PRs.md`. The daily to-do list is written to a document, not presented in chat.

## Step 1: Gather Jira Tickets and GitHub State

1. **GitHub identity & PRs:**
   - Determine my GitHub username dynamically via `gh api user --jq .login`.
   - Fetch all open PRs in `agora-data-tools` (including author, draft status, head/base branches, review decision, reviews, review requests, review threads, issue comments, commits, mergeable state, and status checks).
   - Also check recently merged/closed PRs and open remote branches when investigating tickets that have begun work, since a single Jira ticket can have **one to many PRs**.
2. **Incomplete Jira tickets assigned to me:**
   - Use the Atlassian MCP tools (`getAccessibleAtlassianResources` if needed, `atlassianUserInfo`, and `searchJiraIssuesUsingJql`) to fetch all Jira tickets assigned to me that are not completed (e.g., `assignee = currentUser() AND statusCategory != Done AND status != Resolved`). Exclude tickets in `Resolved` status: they are awaiting validation by a different teammate and are no longer my work, even though they are not `Done`.
   - Note each ticket's key, title/summary, URL, and Jira status.

## Step 2: Determine Actual Status for Each Jira Ticket

Be thorough so the to-do list reflects reality and what actually needs to be done:

1. **Work has not started:**
   - If the ticket has not started (e.g., To Do / Backlog with no associated branches or PRs on GitHub), list **only** the ticket key/link and title.
2. **Work has begun:**
   - Find **all** GitHub PRs (open, draft, or merged) and branches linked to the ticket (by ticket key in branch name, PR title, PR description, or comments). Remember a ticket may have multiple PRs; report the status of each relevant PR.
   - For every open PR, inspect the **actual** state — do not rely on `reviewDecision` or unresolved thread counts alone:
     - Check review threads (`isResolved`, `isOutdated`, and whether the last comment is from the reviewer or the author).
     - Check commit history after the last review's `submittedAt`.
     - Check `ReviewRequestedEvent` vs `PULL_REQUEST_REVIEW` timestamps in the PR timeline (GraphQL `timelineItems`, `itemTypes: [REVIEW_REQUESTED_EVENT, PULL_REQUEST_REVIEW]`) to see if re-review was already requested after addressing comments.
     - Check CI status and approval state.
   - Report a clear, accurate status for each in-progress ticket, such as:
     - `PR open: unaddressed review comments` — only when there are genuinely unaddressed review comments (consistent with `.cursor/commands/address-PR-feedback.md` Step 1b).
     - `PR open: awaiting review` — initial review or awaiting re-review after addressing feedback and requesting re-review.
     - `PR open: approved (ready to merge)` — approved and waiting to merge (note CI failures or merge conflicts if present).
     - `PR draft` — open as a draft PR.
     - `PR Closed - In Review in Jira` — a linked PR has been merged (with no remaining open PRs, or still marked open/in review in Jira), flagging that the Jira ticket status likely needs to be updated.
     - `In progress: branch pushed, no PR yet` or `In progress: no GitHub activity found` — when work is started in Jira without an open PR.
   - If a ticket has multiple PRs, list each PR with its link and actual status so nothing is missed.

## Step 3: Identify Teammate PRs Needing My Review

Use the exact eligibility criteria from `.cursor/commands/review-open-PRs.md` (Step 1) to determine which open PRs by teammates need my review:

- Not authored by me (`author.login != <my_login>`)
- Not a draft PR (`isDraft == false`)
- Not yet approved (`reviewDecision != "APPROVED"`, and no active human `APPROVED` review on the latest commit)
- No unaddressed human "changes requested" (exclude only when a human reviewer's `CHANGES_REQUESTED` review has no subsequent commits, replies, or re-review requests from the author; ignore bot reviews like Copilot)
- In need of review (no human review yet, re-review requested after updates, or author pushed commits after a human `CHANGES_REQUESTED` review)

Add all qualifying teammate PRs to the daily to-do list.

## Step 4: Address PR Comments (Conditional)

- Check whether any of my open PRs qualify under `.cursor/commands/address-PR-feedback.md` (Step 1 and Step 1b: authored by me, non-draft, not approved, with unaddressed feedback / not already awaiting re-review).
- **If one or more PRs qualify:** Read and execute the full workflow in `.cursor/commands/address-PR-feedback.md` to generate `staging/personal_docs/PR_<number>_feedback_plan.md` for each eligible PR.
- **If none qualify:** Skip this step and note in the summary that no open PRs have unaddressed feedback.

## Step 5: Review Open PRs (Conditional)

- Check whether any teammate PRs qualified in Step 3.
- **If one or more PRs qualify:** Read and execute the full workflow in `.cursor/commands/review-open-PRs.md` to generate `staging/personal_docs/colleague_PR_reviews_draft.md`.
- **If none qualify:** Skip this step and note in the summary that no teammate PRs currently need my review.

## Step 6: Report Back

In chat, keep the reply brief: link to the daily to-do document and to any other generated files, and give the safety reminder. Do not repeat the to-do list in chat.

Write the daily to-do list to `staging/personal_docs/daily_todo_<YYYY-MM-DD>.md` (overwriting if it already exists for today). Do not present the to-do list in chat. The document should contain:

1. **Where We Left Off**
   - Briefly summarize what the last thing we worked on was, why we were doing it, and where it was left off. If there are next steps, include them in the Daily To-Do List.
2. **Daily To-Do List (YYYY-MM-DD):**
   - **My Jira Tickets:**
     - Tickets with work in progress (with linked PRs and verified actual status for each).
     - Tickets not yet started (ticket key/link and title only).
   - **Teammate PRs to Review:**
     - Each qualifying PR with link, author, title, and brief review status (or `None` if none qualify).
3. **Generated Artifacts:**
   - Links to any `staging/personal_docs/PR_<number>_feedback_plan.md` files created in Step 4 (or a note that none were needed).
   - Link to `staging/personal_docs/colleague_PR_reviews_draft.md` if created in Step 5 (or a note that none were needed).
4. **Safety reminder:** Confirm that nothing has been committed, pushed, posted to GitHub, or modified in Jira.
