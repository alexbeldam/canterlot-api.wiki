# Anna's Archive Link Feature: Legal Risk Posture

**Status: Implemented, risk accepted**

## Context

Suggesting a book to a club's catalog triggers link scraping against a shadow-library aggregator (Anna's Archive mirrors), which scores candidates and permanently stores the single best-scoring link per file extension on the book's global record. This is real, non-trivial secondary-copyright-infringement exposure, higher risk than any other feature in this product, and is a conscious, retained decision rather than an oversight.

## Mitigating facts

These reduce discovery probability, not liability if discovered:

1. Catalog data, including these links, is only ever exposed through routes gated behind club membership and authentication, never an unauthenticated or public surface. This defeats the most probable enforcement vector: automated anti-piracy monitoring crawlers, which operate anonymously against public URLs and cannot reach auth-gated content.
2. The stored link is the book's information or mirror-listing page on the third-party site, not a direct file or download URL. The user still has to navigate further and pick a mirror themselves.

Neither fact changes what the backend actually does: proactively query, score, and pre-select a specific link to a specific piracy-adjacent aggregator, for every suggested book, before anyone asks.

**Current deviation:** `GET /v1/books/{identifier}` returns the stored links and today does not require an access token, so mitigating fact 1 does not hold for that route until [#207](https://github.com/alexbeldam/canterlot-api/issues/207) ships. When it does, links are gated by authentication; they are still not scoped to club membership, because book records are global and the route has no club in its path.

## Standing constraint

This reasoning is only as strong as every future feature respecting the same authentication boundary. A public club-preview page, server-side-rendered social-share metadata, or any public search or discovery feature that leaks catalog entries would reopen the crawler-discovery vector this posture depends on. Any future feature touching public visibility of catalog or book data must revisit this note before shipping.

How candidates are scored, which mirrors are used, and what is stored is described in [Catalog and Book Pipeline](Catalog-and-Book-Pipeline).

## Harm reduction shipped

The product's Terms of Service and Privacy Policy describe the links accurately as third-party pages about the book, not download links, and include a notice-and-takedown process and explicit non-endorsement and user-responsibility framing.

## Open items

- A legitimate-source parallel link (for example, a link to search a legal source for the book) alongside the scraped link, so the feature isn't presented as a piracy-only funnel. Not yet built.
- This posture should be revisited before any public launch, marketing push, or paid-tier/advertising rollout.
- This is not legal advice. The operator has consciously chosen to accept residual risk rather than remove the feature or obtain a paid legal opinion at this stage, given the project's current hobby and small-scale status.
