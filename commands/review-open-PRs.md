# Review Open PRs

Review all open pull requests in `agora-data-tools` that need a review from me, and write a structured draft review document for me to edit and approve before anything is posted to GitHub.

## Strict Safety Rules

- **Read-only on GitHub.** Do NOT post comments, submit reviews, approve, request changes, add reactions, or modify anything on GitHub.
- Only read PR metadata, diffs, checks, and existing reviews/comments (e.g., via `gh pr list`, `gh pr view`, `gh pr diff`, `gh api`).
- I will review, edit, and approve each draft comment independently before asking you to post anything from my account.

## Step 1: Identify Eligible Open PRs

1. Determine my GitHub username dynamically via `gh api user --jq .login`.
2. Fetch all open PRs in the repository (including author, draft status, review decision, reviews, review requests, comments, commits, mergeable state, and status checks).
3. Include a PR **only** if it meets **all** of the following criteria:
   - **Not authored by me** (`author.login != <my_login>`)
   - **Not a draft PR** (`isDraft == false`)
   - **Not yet approved** (`reviewDecision != "APPROVED"`, and no active human `APPROVED` review on the latest commit)
   - **No unaddressed human "changes requested"** — exclude PRs only when a human reviewer's `CHANGES_REQUESTED` review has not been addressed: the author has pushed no commits after that review's `submittedAt`, and has not replied or requested re-review since. Bot reviews (e.g., Copilot) never count as changes requested, and `reviewDecision == "CHANGES_REQUESTED"` alone is not enough to exclude a PR, since it stays set until a reviewer re-reviews.
   - **In need of review** — e.g., no human review yet, re-review has been requested after updates, or the author pushed commits after a human `CHANGES_REQUESTED` review (ignore bot-only reviews like Copilot when deciding whether a human has reviewed)

## Step 2: Conduct a Thorough Senior-Engineer Review

For each eligible PR:

1. Inspect the PR description, linked Jira ticket/context if referenced, commit history, branch/mergeability state, and CI check results.
2. Read the full diff and inspect surrounding code in the repository to verify correctness, edge cases, data integrity, error handling, test coverage, and adherence to repo conventions.
3. Read existing human and bot review threads so you do not duplicate feedback unnecessarily, and note where agreeing with or building on an existing comment makes sense.
4. Verify that any line numbers you cite for inline comments are valid lines in the PR diff (or note if a comment is a reply to an existing review thread with its comment ID).

## Step 3: Draft Comments (Tone & Style)

- Keep comments concise — not overly verbose.
- Use a **casual, soft, and encouraging** tone rather than dry or blunt.
- Acknowledge what is done well (clean refactors, good tests, thoughtful fixes).
- Frame nits and optional suggestions gently (e.g., "Minor thought:", "Totally optional:", "Super small tip, feel free to ignore:").
- Reserve stronger wording only for real bugs, data-loss risks, or merge blockers — and still keep it collaborative and constructive.

## Step 4: Write the Review Document

Write the output to `docs/colleague_PR_reviews_draft.md` (overwriting or updating it for the current triage date), structured so I can easily edit, approve, and later ask you to post selected comments to GitHub:

1. **Header & instructions:** Briefly explain how to edit comments, check the `- [ ] Post` boxes, and specify the review action (`Comment` / `Approve` / `Request changes`), with a clear note that **nothing has been posted to GitHub**.
2. **Open PR Triage (as of YYYY-MM-DD):**
   - Total open PRs count.
   - Excluded PRs grouped by reason (authored by me, draft, approved, changes requested / not awaiting re-review).
   - Included PRs with links and review status.
3. **Per-PR Section (`## PR #<number>: <title>`):**
   - Metadata: URL, Author, Status, Branch (`head` -> `base`), Head commit SHA, Scope (files/lines), CI status, Approval & prior review status.
   - `### Overall Assessment`: concise senior-engineer summary of strengths, blockers (if any), and key takeaways.
   - `### Draft Comments`: each comment as its own subsection so I can approve/edit independently:
     - Heading with unique ID (`<PR#>-1`, `<PR#>-2`, ...), target location (e.g., `Top-level review summary (Comment / Approve / Request changes)`, `path/to/file.py (lines X–Y)`, or `Reply to <user> on path/to/file.py (line X, comment ID <id>)`), and a short label.
     - Checkbox: `- [ ] Post`
     - Draft comment body in a Markdown blockquote (`>`), ready to be copied/posted verbatim once approved.

## Step 5: Report Back

Summarize the triage results in chat (how many open PRs were found, how many qualified, and which ones were reviewed), link to `docs/colleague_PR_reviews_draft.md`, and remind me that nothing has been posted to GitHub yet.
