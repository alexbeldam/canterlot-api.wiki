# Transactional Writes vs. CAS

**Status: Adopted, in effect for `repositories/beanie/`**

## The problem

A single Mongo document write can already guard against a stale read with a
compare-and-swap (CAS) style conditional filter: match on the expected
current state, apply the update, and check `matched_count` to know whether
the precondition actually held. `change_member_role` in
`repositories/beanie/club_membership.py` is exactly this: the `update_one`
filter includes the membership's expected status, and a `matched_count == 0`
means someone already moved the document out from under the caller. No
session, no transaction, one round trip. This is still the right tool for
any write that only ever needs to guard a single document, and it should stay
the default there.

That stops working the moment one *business* operation has to keep more than
one document consistent with each other. Club ownership transfer
(`transfer_ownership`/`reclaim_ownership` in the same file) needs three
writes to agree or none of them to happen:

1. Promote the incoming owner's `ClubMembershipModel` to `OWNER`.
2. Demote the outgoing owner's `ClubMembershipModel` to `ADMIN`.
3. Update the `ClubModel` itself (`ownership_transferred_at`,
   `protected_former_owner_id`).

Since [#158](https://github.com/alexbeldam/canterlot-api/pull/158)'s
membership extraction, (1) and (2) live in the `club_memberships` collection
and (3) lives in `clubs`: two collections, three documents. A CAS-guarded
`update_one` can only ever protect the one document it targets. If step 1
succeeds and step 2 or 3 fails or races with a concurrent request, there is
no single conditional filter that could have caught that: the club is left
with two members both effectively holding ownership, or a membership
promoted with no matching record on the club side. Retrying the whole
sequence doesn't fix it either, because the first write already committed on
its own.

## Why transactional, not a bigger CAS

The alternative to a real transaction would be trying to simulate one:
adding a version/state field to `ClubModel` that step 3 also has to satisfy,
then manually rolling back steps 1 and 2 if step 3's filter doesn't match.
That's more code than the transaction it's standing in for, and it's still
not atomic: another request can observe the intermediate state between
step 1 committing and the "rollback" of step 1 actually landing, which is
the exact race a transaction exists to remove. Once the guarantee needed is
"all of these documents change together or none of them do," that's what a
database transaction is for, not a hand-rolled protocol on top of
single-document CAS.

Mongo transactions require a replica set. Local development and CI run the
`mongodb/mongodb-atlas-local:8.0` image (see `docker-compose.yml`), which is
a replica set out of the box, so no bootstrap step is needed. This is still
infrastructure cost the CAS path never had to pay, which is why transactions
are reserved for genuinely cross-document writes rather than applied by
default everywhere.

Note that the two approaches aren't mutually exclusive: `transfer_ownership`
and `reclaim_ownership` still filter each `update_one` on the membership's
expected current status, the same CAS-style guard as `change_member_role`.
The transaction doesn't replace that guard, it's what lets three separately
CAS-guarded writes commit or roll back as one unit instead of three
independent ones.

## The `transactional` decorator

`canterlot.hoodie.transactional` (in `src/canterlot/hoodie/transactions.py`,
part of the [Hoodie ODM Extension](Hoodie-ODM-Extension)) wraps the
`start_session()` / `with_transaction(...)` boilerplate so a repository
method doesn't hand-roll it per call. It has two forms:

- **`@transactional`**: runs the body in a transaction and returns whatever
  it returns. Any exception aborts the transaction and propagates to the
  caller unchanged. Use this when there's no expected-conflict branch to
  distinguish from an unhandled bug.
- **`@transactional(on_conflict=<fallback>)`**: same, but a raised
  `TransactionError` (the base class repositories subclass for their own
  conflict types) is caught after the rollback and the call returns
  `<fallback>` instead of propagating. Use this for a method where "the
  precondition didn't hold" is a legitimate outcome, not a bug, for example
  `@transactional(on_conflict=False)` on a `bool`-returning method.

The session is ambient: it lives in a context variable, so the decorated
method takes **no session parameter**, and `Entity` writes and hoodie query
builders inside the body join the transaction automatically. Nested
`@transactional` calls share the outermost call's session and transaction.

### How to use it going forward

1. Decorate the repository method and write it as if there were no
   transaction. The reference signature is
   `BeanieClubMembershipRepository.transfer_ownership`:
   ```python
   @transactional(on_conflict=False)
   async def transfer_ownership(
       self,
       club_id: PydanticObjectId,
       current_owner_id: PydanticObjectId,
       new_owner_id: PydanticObjectId,
       transferred_at: datetime,
   ) -> bool: ...
   ```
   The interface the service sees declares the same `bool`.
2. Use `Entity` methods and hoodie query builders inside the body; they
   enlist in the transaction on their own. The one exception is a bare
   `BulkWriter()`, which does not: use `Entity.bulk_writer()` instead.
3. For each document write that needs its own precondition, keep the
   CAS-style conditional filter (match the expected current state) and check
   `matched_count`. Raise a `TransactionError` subclass (defined next to the
   repository, for example `MembershipConflict`) when it's `0`, instead of an
   assertion or a bare `Exception`. This is what `on_conflict` is watching
   for.
4. An exception that isn't a `TransactionError` still rolls back the
   transaction but is never swallowed: it propagates identically from both
   forms. Only the declared conflict type is converted to the fallback value,
   and a nested call never absorbs a `TransactionError`.
5. Write bodies so they are safe to run twice. Mongo's `with_transaction`
   may retry the callback on a transient error, and hoodie clears its
   pending search-sync work before each attempt.
6. Writes to search-indexed entities inside the transaction skip the
   per-write "wait until searchable" check and are verified together in one
   wait after commit. Atlas `$search` itself cannot run inside a transaction;
   doing so raises `SearchWithinTransactionError`.
7. Reach for this only when a single business operation truly spans
   multiple documents or collections. A method that only ever touches one
   document should stay a plain CAS-guarded `update_one`, no
   `@transactional`.

### A second use: serializing concurrent writers

`BeanieRoundCompletionRepository.record_completion` uses a transaction for a
different reason than keeping several documents consistent. Each member who
finishes a round upserts their completion, then the method counts finishers to
decide whether the round auto-closes. To stop two simultaneous last finishers
from each counting an incomplete set, it first writes `last_completed_by` and
`last_completed_at` on the round document, before counting. Two concurrent
transactions both write the same round document, so one hits a write conflict
and retries, which serializes them. Those two fields exist purely as that
write lock.

## Current users

- `BeanieClubRepository.save_new_club_with_owner` and
  `delete_with_memberships_and_catalog`
- `BeanieClubMembershipRepository.transfer_ownership` and
  `reclaim_ownership`
- `BeanieRoundCompletionRepository.record_completion`

See `tests/hoodie/test_transactions.py` for the decorator's own test suite
(commit, rollback-and-propagate, nesting, and conflict-to-fallback
conversion).

## Applies to

Any new repository method in `repositories/beanie/` whose write has to keep
more than one document (whether in the same collection or a different one)
consistent with each other.
