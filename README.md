# review-comments

A Claude Code skill for handling review feedback on a GitLab MR or a GitHub PR.

A review bot leaves comments. Some are already fixed, some are real, some are stale or wrong. This
skill decides which is which by reading the current code, checks each real finding against the base
branch so only regressions get fixed here, runs a cold review on top, cleans up the comments in the
touched files, then commits, pushes, replies on the threads, and brings the PR description up to date.

## Install

```
/plugin marketplace add naufalhakim23/review-comments-skill
/plugin install review-comments@review-comments-marketplace
/plugin install deep-review@review-comments-marketplace   # optional, used by step 5 when present
```

## Use

Paste an MR/PR URL with review feedback on it, or say "check the MR comments" / "handle the PR review".
With no URL, the skill derives the target from the current branch.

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

Review bots produce a new round on every push, and each fix is new code for the next round to review.
Freeze mode ends that loop. It turns on from the third round, or as soon as a thread points at a line an
earlier review fix wrote. In freeze mode a comment gets code only when it is a regression against the
base that reaches data loss, a crash or a wrong quantity, and the fix restores the base behaviour or is
the smallest guard. Everything else is replied to and ticketed, and once a round has nothing to fix the
skill hands over to a human approver.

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
