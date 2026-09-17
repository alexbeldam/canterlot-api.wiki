# Transactional Writes vs. CAS

**Status: Adopted, in effect for `repositories/beanie/`**

## The problem

A single Mongo document write can already guard against a stale read with a
compare-and-swap (CAS) style conditional filter: match on the expected
current state, apply the update, and check `matched_count` to know whether
the precondition actually held. `change_member_role` and `ban_member` in
`repositories/beanie/club_membership.py` are exactly this: the `update_one`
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

Mongo transactions require a replica set, which is why
`config/database.py`'s `_ensure_replica_set_initiated` auto-initiates a
single-node `rs0` on startup (mirrored in the integration test container
setup): local dev's Mongo used to run standalone, which can't open a
session-scoped transaction at all. This is infrastructure cost the CAS path
never had to pay, which is also why it's reserved for genuinely
cross-document writes rather than applied by default everywhere.

Note that the two approaches aren't mutually exclusive: `transfer_ownership`
and `reclaim_ownership` still filter each `update_one` on the membership's
expected current status, the same CAS-style guard as `change_member_role`.
The transaction doesn't replace that guard, it's what lets three separately
CAS-guarded writes commit or roll back as one unit instead of three
independent ones.

## The `transactional*` decorator family

`repositories/beanie/transactions.py` wraps the
`client.start_session()` / `session.with_transaction(...)` boilerplate so a
repository method doesn't hand-roll it per call. All three variants resolve
the client the same way, internally, from `BEANIE_DOCUMENT_MODELS[0]` (every
Beanie document is initialized against the same client, see `bootstrap_beanie`),
so the decorator itself takes no argument:

- **`@transactional`**: runs the body in a transaction and returns
  whatever it returns. Any exception aborts the transaction and propagates
  to the caller unchanged. Use this when there's no expected-conflict branch
  to distinguish from an unhandled bug.
- **`@transactional_or_false`**: same, but a raised
  `TransactionError` subclass is caught and turned into `return False`
  instead of propagating. Use this for a `bool`-returning repository method
  where "the precondition didn't hold" is a legitimate outcome, not a bug.
- **`@transactional_or_none`**: same idea for a method that
  otherwise returns `T`; a `TransactionError` becomes `None` instead of `T`.

### How to use one going forward

1. Give the decorated method an `AsyncClientSession` as its first parameter
   after `self` (the decorator injects it, so callers never pass it):
   ```python
   @transactional_or_false
   async def transfer_ownership(
       self,
       session: AsyncClientSession,
       club_id: PydanticObjectId,
       ...
   ) -> None: ...
   ```
   The public signature callers see (and what the `ClubMembershipRepository`
   interface declares) omits `session` and returns `bool`/`T | None`: that
   translation is exactly what the decorator's PEP 695 generic
   (`[S, T, **P]`) and `Concatenate` typing encodes.
2. **Pass `session=session` to every Beanie call inside the body.** A write
   or read that omits it runs outside the transaction and defeats the whole
   point. Nothing enforces this at the type level, so check it by hand on
   every call you add inside a transactional method.
3. For each document write that needs its own precondition, keep the
   CAS-style conditional filter (match the expected current state) and check
   `matched_count`. Raise a `TransactionError` subclass (defined next to the
   repository, e.g. `MembershipConflict`) when it's `0`, instead of an
   assertion or a bare `Exception`. This is what the decorator's `except
   TransactionError` clause is watching for.
4. Pick the variant by what the method already returns: `bool` →
   `transactional_or_false`, an optional entity/value → `transactional_or_none`,
   anything else (or "a bug here should always propagate") → `transactional`.
5. An exception that isn't a `TransactionError` still rolls back the
   transaction (it happened inside `session.with_transaction`'s callback),
   but is never swallowed: it propagates out of all three variants
   identically. Only the declared conflict type gets converted to a clean
   return value.
6. Reach for these only when a single business operation truly spans
   multiple documents or collections. A method that only ever touches one
   document should stay a plain CAS-guarded `update_one`, no session, no
   `transactional*` wrapper.

See `tests/repositories/test_transactions.py` for the decorator's own test
suite (commit, rollback-and-propagate, and the conflict-to-`False`/`None`
conversion), and `BeanieClubMembershipRepository.transfer_ownership`/
`reclaim_ownership` for the reference real-world usage.

## Applies to

Any new repository method in `repositories/beanie/` whose write has to keep
more than one document (whether in the same collection or a different one)
consistent with each other.
