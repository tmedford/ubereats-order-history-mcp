# Working on this repo

- Read-only connector. Never add an Uber operation that changes state (orders, carts, tips, ratings, payments).
- Data comes from Uber Eats' own RPCs (`src/ubereats/rpc.ts`), run as same-origin `fetch()` inside the real Chrome. Don't scrape rendered pages; the receipt is parsed only through `data-testid` hooks.
- Money is dollars rounded to cents; fare debit lines are negative. Keep `itemsMatchSubtotal` honest: flag mismatches, never paper over them.
- Every new response shape gets a scrubbed fixture (`scripts/capture.mjs` then `scripts/scrub-fixtures.mjs`), and a test that asserts on real values.
- `captures/` holds real personal data and is gitignored. Never commit it and never paste it into issues.
- Before a PR: `npm run typecheck && npm run lint && npm test`, and `npm run test:e2e` when touching the browser, auth or RPC layers.
- Reviews: CodeRabbit is rate-limited. Batch all fixes for a review round into one push, then comment `@coderabbitai review` once. Pushes do not trigger re-reviews on their own. `main` merges need an approving review, which CodeRabbit gives once its comments are resolved (`request_changes_workflow`).
- Code standards: read `.claude/rules/code-standards.md` before writing or reviewing code (rules CS-1…CS-11; every change leaves the codebase the same size or smaller for the same capability).

## Claude review loop (required for every pull request)

Use this loop for every pull request in this repo. Do not ask the owner to review or merge until it is finished.

1. Open the PR, then comment `@claude review` on it. The `claude-review` workflow answers with findings for the commit it names.
2. Read every finding in that reply. Fix each real one on the same branch, commit, and push.
3. Comment `@claude review` again on the new head commit. Repeat steps 2 and 3 until the latest review for the current head commit reports no findings.
4. Confirm the review names the current head SHA before you trust it. A review of an older commit does not count.
5. Only then ask the owner to merge. Never merge yourself, and never bypass review requirements with an admin override unless the owner names that exact override.

If the repo has no `claude-review` workflow, say so and stop. Do not invent a substitute review.
