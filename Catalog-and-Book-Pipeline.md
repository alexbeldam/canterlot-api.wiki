# Catalog and Book Pipeline

**Status: Implemented, with external search partially complete**

How books enter the system, how their download links are scored, and how the club catalog is searched and edited. The legal posture behind the link scraping is in [Anna's Archive Link Feature: Legal Risk Posture](Annas-Archive-Legal-Risk-Posture).

## Suggesting a book

`POST /clubs/{club_slug}/catalog` adds a book to a club's catalog from an external provider result. It returns `201` when the entry is new and `200` (with the existing entry) when the club already has the book, so a client can tell the two apart without reading the body. Concurrent suggestions of the same book for one club are deduplicated by a unique index, so a race cannot create two entries.

The first time a book is suggested anywhere, it is stored as a global record and link scraping runs against the Anna's Archive mirrors. A later suggestion of a book that already exists reuses the record, adds links only for file formats it is missing, and backfills missing metadata (year, page count, ISBNs, description, cover, authors, categories, languages).

## Link scoring

Each scraped candidate is scored against the book and kept only if it scores at least **0.65**. The score is a weighted sum:

| Component | Weight |
|---|---|
| Title similarity | 0.5 |
| Author similarity | 0.3 |
| Language match | 0.2 |

When the book has no authors, or the candidate or request has no languages, that component is dropped and its weight redistributed across the others. A language match is full (1.0) when the language and region agree and base (0.6) when only the base language does; a candidate with a language that matches none of the requested ones is skipped.

The single best-scoring link per file extension (PDF, EPUB) is stored on the book.

## Mirrors

Anna's Archive is reached through a pool of mirror domains. The preferred mirror is tried first; if it fails, all mirrors are tried together and the first to answer becomes the preferred one. Partial failures are tolerated: a suggestion still succeeds with whatever links were found, including none. Scraping uses a browser-impersonating HTTP client and parses the result pages, deduplicating by file hash.

## Removing a book

`DELETE /clubs/{club_slug}/catalog/{identifier}` is allowed for the club's Owner, its Admins, and the member who suggested the book. It returns `409 BOOK_LOCKED_IN_ACTIVE_ROUND` while the book is the active round's book or is in its candidate pool.

## Viewing and searching the catalog

`GET /clubs/{club_slug}/catalog` returns a page of entries. Sort keys are `suggested_at`, `title`, `author` and `year`; title, author and year sort through the joined book record. Passing `q` switches to a fuzzy Atlas Search over the club's books, ordered by relevance, and cannot be combined with `sort_by` (that returns `422`). See [Hoodie ODM Extension](Hoodie-ODM-Extension) for how the search is built.

## Searching external books

`GET /books/external` (club members only; the club's preferred languages weight the results) queries every configured provider concurrently and skips any that fail. Results are ranked by relevance (85%) and completeness (15%: cover, year, authors, ISBN present), with an exact ISBN match first. Upstream results are cached in Redis for five minutes per page window, and a search with no results is not cached. Provider pages are fetched in chunks of 40.

Not built yet: checking the internal book collection first, marking each result's source, and deduplicating across them (issue [#118](https://github.com/alexbeldam/canterlot-api/issues/118)). Unifying search and link scoring is tracked in [#153](https://github.com/alexbeldam/canterlot-api/issues/153).

## Ratings

A book's rating is global, not per club: the average and count are aggregated over every user's reading history, and the average is `null` (never `0`) when nobody has rated it. Ratings run from 0.5 to 5.0 in half-star steps.
