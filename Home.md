# Canterlot API Wiki

Canterlot is the backend for a book club management app: club creation and administration, a role-based member hierarchy, invitations, a collaborative catalog of book suggestions, and reading-round orchestration (candidate selection, voting or random draw, and progress tracking), alongside each user's account and profile.

This wiki is the permanent home for the cross-cutting business rules, non-functional requirements, and reference material behind the API. For endpoint-level request/response schemas, use the live interactive documentation (Swagger UI) at `/docs` on the running API; this wiki covers the rules and design decisions those endpoints implement, plus a static map of what exists.

## Where to start

- **[API Endpoint Reference](API-Endpoint-Reference)** — every implemented route, grouped by resource.
- **[Progress and Roadmap](Progress-and-Roadmap)** — what's built, partial, or not started, per domain.

## Access Control & Authentication

- [Club Role Hierarchy](Club-Role-Hierarchy)
- [Authorization and Resource Ownership](Authorization-and-Resource-Ownership)
- [Verified Email Gate on Cross-Resource Mutations](Verified-Email-Gate-on-Cross-Resource-Mutations)
- [Email Verification via Trusted OAuth Providers](Email-Verification-via-Trusted-OAuth-Providers)
- [Authentication Provider Extensibility](Authentication-Provider-Extensibility)
- [Rate Limiting on Authentication Endpoints](Rate-Limiting-on-Authentication-Endpoints)

## Account & Profile

- [Profile Endpoint Shape](Profile-Endpoint-Shape)
- [Account Tiers and Usage Limits](Account-Tiers-and-Usage-Limits)
- [Badges: Bonus and Achievement](Badges-Bonus-and-Achievement)
- [User Engagement Tracking](User-Engagement-Tracking)

## Reading Rounds & Voting

- [Reading Round Candidate Selection](Reading-Round-Candidate-Selection)
- [Vote Tally System](Vote-Tally-System)
- [Book Re-Eligibility and Familiarity Weighting](Book-Re-Eligibility-and-Familiarity-Weighting)
- [Round Conclusion](Round-Conclusion)
- [Reading Round Deadlines and Reminder Emails](Reading-Round-Deadlines-and-Reminder-Emails)

## Communications

- [Notification Emails](Notification-Emails)

## Legal & Compliance

- [Anna's Archive Link Feature: Legal Risk Posture](Annas-Archive-Legal-Risk-Posture)

## Product Decisions

- [Product Decisions](Product-Decisions)

## Reference

- [Non-Functional Requirements](Non-Functional-Requirements)
- [Embedding vs Extracting Related Data](Embedding-vs-Extracting-Related-Data)
- [Transactional Writes vs CAS](Transactional-Writes-vs-CAS)
- [Progress and Roadmap](Progress-and-Roadmap)
