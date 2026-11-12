# Hoodie ODM Extension

**Status: Implemented**

`canterlot.hoodie` (`src/canterlot/hoodie/`) is an internal extension layer on top of `beanie.Document`. Models and repositories import from it instead of from `beanie` directly. This page is the conceptual overview and decision guide; the exact signatures and parameters live in each public class and function's own docstring, and `src/canterlot/hoodie/__init__.py` carries a module-level summary.

## What it gives you

| Piece | What it does |
|---|---|
| `Entity` and `searchable(...)` | Subclass `Entity` instead of `Document` and mark fields with `searchable(...)` to get an Atlas Search index that is built and kept in sync automatically. |
| `Entity.search()` and `SearchQuery` | A fluent Atlas Search query builder bound to the entity's own index. |
| Write-through sync (`synced`) | Every write is verified against the search index before the call returns. |
| `transactional` | Runs a body inside a real multi-document Mongo transaction. |
| `init_hoodie` and `DatabaseManager` | Startup registration, index provisioning, and teardown. |
| Link helpers | `link_id`, `Entity.to_link()`, and forward-reference completion for `Link` and `BackLink` fields. |

## Search indexes

Mark fields with `searchable(...)` on an `Entity` subclass and name the index in `Settings.search_index`. At startup, `init_hoodie(database)` creates the index, or updates it in place when the field set has changed (it hashes the schema to detect drift). Index builds are bounded to four at a time, and startup waits until each index is ready. The searchable types are strings and collections of strings (including nested-model paths).

Current indexes:

| Index | Entity | Fields |
|---|---|---|
| `books_search` | `BookModel` | title, authors, isbn_10, isbn_13 |
| `clubs_search` | `ClubModel` | name, slug |
| `users_search` | `UserModel` | name, username |

`init_hoodie` must be called once, after every `Entity` subclass has been imported. `reset_hoodie` drops the search indexes before dropping the collections, and the seed script's full wipe goes through it.

## Write-through search consistency

Atlas Search is eventually consistent, so a freshly written document can be missing from a search for a moment. Hoodie closes that gap: `Entity`'s own `insert`, `save`, `replace`, `update`, `insert_many` and delete verify the write against the entity's index before returning, so a caller never sees a write as done while a search would still miss it. A write that never becomes searchable surfaces as an `ExceptionGroup` of `DocumentNeverSearchableError`.

Things to know:

- Writes are slower than plain Beanie by the index lag. The polling intervals are tunable through `HoodiePollingConfig` (the `hoodie` field on `Settings`), and tests substitute faster ones.
- Bulk writers skip verification. Use `sync_search` as the explicit escape hatch when you need it after one.
- Free functions can opt in with `@synced`.

## Search queries

`Entity.search()` returns a `SearchQuery` with `text`, `filter_in`, `filter_equals`, `filter_not_equals`, `phrase`, `should`, `facet`, `project`, `scored` and `limit` clauses. Run it with `to_list()`, `async for`, or `paginate()`, which returns a `SearchPage`.

`SomeEntity.find(match).search(...)` extends this:

- Pass a `Link` field and it becomes a `ForeignSearchQuery`: it searches the link target's own index, scoped by `match`, and pairs each result with its owner. The club catalog `q` search uses this to fuzzy-match books within one club.
- Pass no field and it returns a `SearchQuery` pre-scoped by `match`, for a Mongo filter that Atlas clauses cannot express directly.

## Transactions

See [Transactional Writes vs CAS](Transactional-Writes-vs-CAS) for when to use `@transactional` and how its two forms behave. Hoodie-specific points: the session is ambient (no session parameter), nested calls share the outermost transaction, and every write's search-sync wait is batched into one wait at commit. `$search` cannot run inside a transaction, so doing so raises `SearchWithinTransactionError`.

## Links

Cross-collection references are declared as `Link[...]` and read back with `link_id(...)`, which returns the id whether the value is a `Link` or an already-fetched document. See [Embedding vs Extracting Related Data](Embedding-vs-Extracting-Related-Data) for the convention on when a reference is a `Link` and when it stays a raw id.

## Startup and teardown

- `DatabaseManager.open`, `reset` and `close` own the client lifecycle. The app opens it at startup; `just seed` calls `reset()` for a full wipe before reseeding.
- `canterlot.hoodie.testing` holds test-only support (`disable_search`, `override_registry`, `override_polling_config`, `registered_entities`, `delete_all_entities`, and related). It is deliberately not re-exported from `canterlot.hoodie`, so no production function takes a parameter that only tests use.

## Where the tests run

`tests/hoodie/` is part of the real-Mongo integration tier (a `mongodb-atlas-local:8.0` container per test worker) and is marked `integration` automatically. See CONTRIBUTING for how `just test` and `just test-integration` split.
