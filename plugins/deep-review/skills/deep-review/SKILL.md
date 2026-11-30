---
name: deep-review
description: Deep, evidence-backed code review that reads past the diff. Traces every caller of changed code, checks the change against its stated intent (ticket, commits, PR body), hunts the failure classes that actually hurt production (atomicity, concurrency, swallowed errors, sibling paths), and drops any finding a clean-context verifier cannot prove from file:line evidence. Three levels (low for a fast pass, medium by default, high for the full blast radius), picked from the diff's size and risk unless given. Two modes, local (no argument, reviews uncommitted plus unpushed work before you push) and PR (a PR number or URL, reads prior review threads per SHA and reports open/closed dispositions). Use when the user says "deep review", "review before I push", "review this PR deeply", or invokes /deep-review. Heavier than /code-review, which reads the diff only; lighter than a review that runs the app.
---

# Deep review

Most review misses are not in the diff. They are in the caller that now gets different behavior, the
sibling path that does the same thing and was not touched, or the claim in the PR body that the code
does not actually back. This skill makes those three places mandatory reading, and makes every finding
carry proof.

Write in full sentences while running this skill, even if a terse output style is active. A finding
is a causal chain (this caller, in this transaction context, reaches this line, so this happens) and
compression breaks the chain. Terse is fine for the summary line, not for the finding.

## Arguments

| Input | Mode | Target |
|---|---|---|
| (none) | local | uncommitted changes plus commits not on the base branch |
| `<number>` or PR URL | PR | the PR's head SHA |
| `--base <ref>` | local | override the base (default: `origin/HEAD`, else `origin/main`) |
| `--level low\|medium\|high` | either | how deep to go; picked automatically when omitted (see Levels) |
| `--since <sha>` | either | review only what changed after `<sha>` (a later review round); callers are still traced in the full tree |
| `--post` | PR | after showing the report, post it to the PR (asks first) |
| `--quick` | either | alias for `--level low`, kept for old habits |

## Levels

Most of the cost is in three places: tracing callers far out, the clean-context verifier, and running
tests. Reading the diff is cheap. The level decides how much of those three to do.

| | low | medium | high |
|---|---|---|---|
| Changed functions read in full | yes | yes | yes |
| Callers traced | direct callers | one hop out, plus sibling paths | every caller, multi-hop, all siblings |
| PR body and ticket claims checked | no | yes | yes |
| Base-branch label | P1 only | every finding | every finding |
| Prior threads reconciled (PR mode) | no | yes | yes |
| Verifier subagent | none | only when a P1 or P2 is found | always |
| Tests | CI status only | targeted tests | targeted tests, lint and type parity with the parent |

**Picking the level when none is given.** Size the diff (`git diff --shortstat <base>...HEAD`, or
`<since>..HEAD`) and look at what it touches:

- **low**: docs, comments, config, tests only, or under about 50 changed lines of code.
- **medium**: everything else, the default.
- **high**: over about 400 changed lines, or any change to a migration or schema, money or price
  calculation, auth, permissions or tenant scoping, a transaction boundary, locking or concurrency, a
  queue or webhook consumer, or a public API contract. Risk beats size: a 10-line change to a tenant
  filter is high.

Say the level and why in the first line of the report, so the author can ask for another one.

**Escalate mid-review, never de-escalate.** If a low pass finds a P1 or touches a risk area the size
check missed, finish at medium. If a medium pass finds a P1 whose chain crosses more than one hop,
trace that chain at high depth. Low is a quick look before pushing; it does not stand in for the review
before a merge, because the bugs that hurt most usually sit one caller away from the diff.

## Phase 1: Intent

At low, read the commit subjects and skip the rest of this phase.

Find out what the change is supposed to do before judging how it does it. A review without intent can
only find crashes; a review with intent finds "this does not do what it says."

- **Local:** `git log <base>..HEAD --format='%h %s%n%b'`, branch name, and the ticket id in it
  (`ABC-1234` style). If the ticket's tracker is connected (an MCP server or CLI), read the ticket.
- **PR:** `gh pr view <n> --json title,body,headRefOid,baseRefName,files,commits`. Read the body
  closely; every claim in it ("covers the sibling paths", "no behavior change", "idempotent") is a
  hypothesis to verify in Phase 4.

Write down: the stated goal, the explicit claims, and the acceptance criteria if any.

## Phase 2: Prior review state (PR mode)

Skipped at low. Pull everything already said so the review builds on it instead of repeating it.

GitHub shown; on GitLab use the `glab api` equivalents (`merge_requests/<n>/discussions`).

```bash
gh api repos/{owner}/{repo}/pulls/<n>/comments --paginate   # inline, has commit_id
gh api repos/{owner}/{repo}/pulls/<n>/reviews --paginate
gh api repos/{owner}/{repo}/issues/<n>/comments --paginate  # summary reviews
```

For each prior finding, record which SHA it was written against, and in Phase 4 classify it at the
current head as **closed** (cite the commit and line that fixed it), **still open**, or **disputed**
(the code shows the finding was wrong, cite why). Never repost an open finding as new.

## Phase 3: Map the change and its blast radius

This phase is what separates this skill from a diff read. The level sets how far steps 5 and 6 go; do
not skip the phase itself to save time.

1. **Read the repo's own rules first.** `CLAUDE.md`, `AGENTS.md`, and any docs they point to that
   cover the touched area (testing guide, migration guide, architecture). The repo's written rules are
   review criteria. Then read the repo's known traps, if any exist: `.claude/review-traps.md` in the
   reviewed repo (shared with the team, committed), and `~/.claude/review-traps/<repo-name>.md` (private
   notes that should not live in the repo). A trap that shipped a bug before is the cheapest finding to
   check.
2. **Get the diff.** With `--since`, the diff is `<since>..HEAD`; everything else still reads the full
   tree. Local: `git diff <merge-base>` (committed and uncommitted together, plus
   `git status --porcelain` for untracked files). PR: check out the head in a worktree
   (`git worktree add /tmp/... <sha>`) or work from `gh pr diff` and read files at the head ref.
3. **Read every changed function in full**, not just the hunk. Read its enclosing class or module.
4. **List the changed contracts.** For each changed function, method, query, schema, type, config
   key, or event payload, write one line: what it did before, what it does now. Contract changes that
   look like refactors are where most bugs hide (one INSERT became N, sync became async, throws became
   returns null, a field became optional).
5. **Trace the callers** of each changed contract (`grep`, LSP references), as deep as the level says. For each caller record:
   is it inside a transaction, how does it handle errors, what input sizes can reach it, is it on a
   hot path. A caller that the change silently breaks is a finding even if the caller is not in the
   diff.
6. **Find the siblings** (medium and high). Search for code that does the same job by a different path (the import path
   next to the bulk path, the v1 handler next to v2, the public endpoint next to the dashboard one).
   If the change fixes a bug in one, check whether the others have the same bug.

## Phase 4: Review

Go through `references/checklist.md` against the changed code, its callers, and its siblings. Check
each Phase 1 claim against the code. Check the tests: do they exercise the real failure mode, or a
fake that fails before reaching it?

Severity:

- **P1**: will cause data loss, wrong data, a security hole, a silent failure, or an outage on a
  realistic path. Blocks merge.
- **P2**: real defect on a less likely path, or a broken invariant nothing enforces yet. Fix or file a
  tracked follow-up.
- **P3**: test gap, misleading name or message, missing evidence. Worth doing, not blocking.

Do not report style, formatting, or naming preferences unless the name actively misleads. Do not
report "consider adding" without a concrete failure it would prevent.

At medium and high, for every finding, check the base branch as well (`git show origin/<base>:<path>`). If the base
already fails the same way, label it **pre-existing**: still report it, but the author can file it
instead of fixing it in this change. A review that mixes regressions with old debt makes a PR look
worse than it is and drags review rounds out.

Every finding must have:

- **Location**: `path:line` at the reviewed SHA.
- **Failure scenario**: concrete input or state, the path it takes (with `file:line` hops), and the
  observable wrong outcome. "Could be a problem" is not a scenario.
- **Evidence**: the lines that prove each hop. If a hop is inferred, say so.
- **Fix**: the smallest change that closes it, and where it belongs (prefer the shared function all
  callers route through over patching one caller).
- **Base**: regression, or pre-existing on the base branch, with the base line that shows it (P1 only
  at low).

## Phase 5: Verify (clean context)

At high always, and at medium when at least one P1 or P2 survived Phase 4, spawn one `general-purpose`
subagent with no conversation history. Skip it at low. Give it the
repo path, the SHA, and the findings list (location, scenario, evidence, nothing else). Prompt:

> You are verifying code review findings. Each one is presumed wrong until you prove it from the code.
> For each finding, open every cited file:line at <sha> in <repo path>, follow the causal chain hop by
> hop, and check for anything that breaks it (a guard upstream, a transaction the reviewer missed, a
> caller that cannot actually reach it, a test that already covers it). Return per finding:
> CONFIRMED (chain holds, cite the lines), PLAUSIBLE (chain holds except one inferred hop, name it),
> or REJECTED (cite the line that breaks it). Do not add new findings.

Drop REJECTED findings, and list them under "Considered and dropped" in the report so the author
sees what was ruled out. Keep PLAUSIBLE ones labelled as such.

## Phase 6: Tests

State plainly whether tests were run. At low, report CI status only. At medium and high, in local mode,
if the repo has a fast targeted command for the touched package, run the tests that cover the changed
code and report the exact command and result. At high, also compare lint and typecheck counts with the
parent commit.
Do not run the full suite or anything that needs production access. In PR mode, report CI status from
`gh pr checks <n>`, and when the PR's branch is checked out locally, run the targeted tests too. A red
check on a file the PR does not touch belongs to the base; say so, with the failing line.

## Phase 7: Report

```markdown
## Deep review: <title or branch>
**Mode:** local | PR #<n>  **Level:** low | medium | high (<why>)  **SHA:** `<short>`  **Base:** `<ref>`

### Summary
<3-6 sentences: what the change does, whether it meets its stated intent, the main risk.>

### Findings
- **P1** `path:line` (regression | pre-existing): <one-sentence defect>
  <failure scenario with file:line hops> <fix>
- ...

### Prior findings (PR mode)
| Finding | Raised at | Status at head | Evidence |

### Blast radius checked
<changed contracts, callers traced, siblings checked, in a few lines, so the author sees coverage>

### Considered and dropped
<findings the verifier rejected, one line each with the reason>

### Tests
<ran: exact command and result | not run, and why | CI status>

### Verdict
Ready to push | Fix P1s first | Approve | Request changes | Comment
```

If there are no findings, say what was checked, not just "no issues found".

## Posting (PR mode, `--post` only)

Show the report first and ask before posting; it goes out under the user's GitHub account. Post the
summary with `gh pr comment`, and P1/P2 findings as inline comments on the head SHA via
`gh api repos/{owner}/{repo}/pulls/<n>/comments -f commit_id=<sha> -f path=... -F line=... -f side=RIGHT -f body=...`.
Follow the repo's PR comment conventions if a memory or skill defines them. No AI attribution footer.
