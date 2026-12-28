# Implement Jira Ticket

Implement the Jira ticket identified in the user's command.

Follow all repository engineering instructions in AGENTS.md.

Execute the following workflow autonomously:

1. Retrieve the Jira ticket and all relevant linked context.
2. Investigate the codebase, documentation and relevant data schemas.
3. Download the linked data and investigate its structure (the least amount of data possible).
4. Determine the acceptance criteria.
5. Create an implementation plan.
6. Check whether any decisions require human approval.
7. Check if there is work that needs to be done before ticket implementation (example: infrastructure updates). If so, document it in the plan as a pre-requisite and stop.
8. Before switching branches or modifying files, check whether the current worktree has uncommitted changes, untracked work, or other agents actively working in it. If so (or whenever working concurrently with other agents), do not switch branches or overwrite existing work; instead, create a separate git worktree for the ticket's isolated feature branch from the appropriate base branch (for example, `git worktree add ../<repo>-<ticket-id> -b <ticket-id> <base-branch>`) and perform all implementation, testing, and git operations inside that worktree. Otherwise, create an isolated feature branch from the appropriate base branch.
9. Implement the required changes.
10. Write or update tests.
11. Run all applicable quality checks.
12. Review the complete diff against the acceptance criteria.
13. Resolve identified issues.
14. Commit and push the changes.
15. Create a draft pull request with a comprehensive description.
16. Return the pull request URL, test results and any outstanding concerns.

Do not pause between steps unless a genuine blocker or approval requirement is encountered.

Make reasonable, low-risk implementation decisions independently and document them in the pull request.

Do not merge the pull request.