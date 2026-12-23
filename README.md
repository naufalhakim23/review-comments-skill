# review-comments

**Stop the AI review loop.**

One real merge request went through 25 rounds of AI review. Every push triggered a new review, and most
of the later comments were about edge cases in the fixes for earlier comments.

This Claude Code skill handles review comments on GitHub PRs and GitLab MRs, and knows when to stop:

- **Checks before it fixes.** Each comment is verified against your current code, then against the base
  branch. Only problems your branch introduced get fixed here. Older ones get a ticket.
- **Freezes the loop.** From the third round, or once the bot starts reviewing your fixes, only serious
  regressions get code: data loss, a crash, wrong saved data or a security hole.
- **Closes the round.** It tests, commits, pushes, and replies on each thread with the commit or ticket.
  Resolving threads and approving the merge stay with you.

## Install

```
/plugin marketplace add naufalhakim23/review-comments-skill
/plugin install review-comments@review-comments-marketplace
/plugin install deep-review@review-comments-marketplace   # optional, used by step 5 when present
```

## Use

Paste an MR/PR URL with review feedback on it, or say "check the MR comments" / "handle the PR review".
With no URL, the skill derives the target from the current branch.

## Freeze mode

A bot reviews every push, and every fix is new code for it to review. Freeze mode is the stop rule.

It turns on when either is true:

- this is the third review round or later
- a comment points at a line that an earlier review fix wrote

After that, a comment gets code only if it is a serious regression against the base branch, and the fix
restores the base behaviour or is the smallest guard. Everything else gets a reply, plus a ticket when it
matters, listed under "Known gaps" in the PR description. When a round has nothing left to fix, the skill
hands over to a human approver.

## Flow

1. Resolve the target (URL, or the MR/PR for the current branch)
2. Pull every open thread, paginated, keeping only those whose last comment is not yours
3. Verify each comment against the code on the current branch: already handled / valid / not valid,
   then check each valid one against the base branch: regression (fix) / pre-existing (ticket) /
   not a regression (reply)
4. Fix the regressions at the root, with every new check seen failing first, and run every test layer
   the change touches (unit, integration, typecheck, lint) compared against the parent
5. Run a cold review over the same branch before committing (`deep-review` if installed, else
   `/code-review`), and put its findings through the same base-branch check
6. Clean up the comments in every file the branch touched
7. Commit and push; merge the base in rather than rebase on squash-only repos
8. Reply on each thread citing the pushed SHA or the ticket
9. Update the PR description (tests, counts, proof, follow-up tickets) and, if wanted, the ticket
10. Report grouped by verdict

Replies come after the push. A reply citing a SHA nobody can open is worse than no reply.
Resolving threads stays a human decision.

Stacked MRs are handled explicitly: when a chained branch gets a finding on a file its parent owns, the
fix is committed on the parent, then merged forward, so both MRs carry it.

## deep-review

A separate plugin in this marketplace, usable on its own. It reviews a change past its diff: it traces
every caller of the changed contracts, checks sibling paths, holds the PR body's claims to the code,
labels each finding as a regression or pre-existing on the base branch, and has a clean-context
verifier drop any finding it cannot prove from `file:line` evidence.

- Local mode (`/deep-review`, no argument): uncommitted plus unpushed work, before you push.
- PR mode (`/deep-review <number|url>`): the PR head, with prior review threads reconciled per SHA.
- Levels (`--level low|medium|high`): low is a fast pass (direct callers, no verifier, CI status
  only), medium is the default (one hop of callers plus siblings, verifier only when a P1 or P2 is
  found, targeted tests), high is the full blast radius. Picked from the diff's size and risk when
  omitted; risky areas (migrations, money, auth, tenancy, transactions, concurrency) always go high.
- `--since <sha>` reviews only what changed after that commit, for later review rounds.

Repo-specific traps are read from `.claude/review-traps.md` in the reviewed repo (shared) and
`~/.claude/review-traps/<repo-name>.md` (private), when present.

## Requirements

- `glab` authenticated for GitLab, `gh` authenticated for GitHub
- `python3` for the thread-parsing snippets

## Bundled skills

- `review-comments` — the main flow above
- `code-review` — a standalone cold-diff review skill, used by step 5. Claude Code's built-in
  `/code-review` takes precedence when it is installed; this one is the fallback so the flow works
  without it. It reports findings and never commits or posts them.

## License

MIT
