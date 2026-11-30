# Deep review checklist

Apply to the changed code, every caller traced in Phase 3, and every sibling path. Each item is a
question; answer it from the code, not from the diff description.

## Atomicity and partial writes

- Did a single statement become several (chunking, loops, split writes)? If so, what makes them all
  or nothing when the caller has no transaction?
- Are two related writes (entity plus audit row, record plus outbox event, DB plus cache) in the same
  transaction? If not, what state is left when the second fails?
- Does any side effect (HTTP call, queue publish, email, cache write) fire before the transaction
  commits? What happens if the commit then fails?
- Are retries idempotent, or can a retry double-apply?

## Errors that look like success

- Is there a `catch` that logs and continues inside a transaction? Postgres aborts the transaction on
  error, so later statements fail or the commit rolls back while the caller reports success.
- Does an error path return a default (empty list, null, 0, cached value) that a caller treats as a
  real answer, and maybe caches?
- Does the user get a message they can act on, or a generic 500? Does the response leak internals?

## Concurrency

- Read, compare, then write on shared state (Redis keys, counters, "latest version" pointers, status
  columns) without an atomic operation or a lock? Walk two requests interleaving.
- Can an older, slower response overwrite a newer one?
- Unique constraints, `ON CONFLICT`, or row locks where two writers can race to create the same thing?

## Limits and scale

- Unbounded input reaching a bounded resource: Postgres 65,535 bind parameters per statement, IN-list
  sizes, payload limits, Lambda timeout and payload size, memory for full-table loads.
- Queries without LIMIT whose result feeds a loop or a single statement.
- N+1 queries introduced inside loops.

## Contract changes

- Return type, nullability, thrown vs returned errors, sync vs async, ordering guarantees. Which
  callers relied on the old behavior?
- Schema and migration: backward compatible with the currently deployed code during rollout? Default
  values and NOT NULL on existing rows? Locks on large tables?
- API shape: does any client (web, mobile, extension, other service) still send or expect the old
  shape? Is deploy order between services stated?

## Security and tenancy

- Every query on tenant data scoped by the tenant key (org id or equivalent), including new ones in
  helpers and background jobs.
- Values that should come from the server (prices, totals, ids, permissions) accepted from the client.
- Authz checked on the new endpoint, not only authn.
- Secrets, tokens, or personal data in logs or error messages.

## Intent

- Does every claim in the PR body or commit message hold in the code?
- If the change fixes a bug, does it fix it at the root (the shared function) or only in the path the
  ticket named? Do the siblings still have it?

## Tests

- Does the test exercise the real failure (real database error, real constraint, real concurrency), or
  a fake that throws before reaching the code under suspicion?
- Would the test fail on the parent commit? If the change is a bug fix and nothing would fail, that is
  a P3 at minimum.
- Assertions on observable outcomes (rows in the DB, response body) rather than mock call counts.
