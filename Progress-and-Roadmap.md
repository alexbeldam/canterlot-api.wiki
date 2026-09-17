# Progress and Roadmap

Current build status across every domain, current as of this page's last update. Status legend: **Done** (fully implemented and tested), **Partial** (some but not all of the domain's functionality exists), **Not started**.

## Overall

| Domain | Completion |
|---|---|
| Auth | 75% |
| Club | 93% |
| Catalog | 79% |
| Reading Session | 50% |
| Voting | 0% |
| User | 50% |
| Notification | 0% |
| Tier | 0% |
| Badge | 25% |
| **Total** | **66%** |

## Auth

| Capability | Status |
|---|---|
| Register with username & password | Done |
| Verify email | Done |
| Sign in with Google | Done |
| Log in with username & password | Done |
| Refresh access token | Done |
| Log out | Done |
| View connected authentication providers | Done |
| Link a new authentication provider | Done |
| Disconnect a linked authentication provider | Done |
| Change display name | Done |
| Change username | Done |
| Change email | Not started |
| Change password | Done |
| Manage avatar selection | Done |
| Log out of all devices | Not started |
| Link Gravatar account | Done |
| Freeze (deactivate) account | Not started |
| Delete account | Not started |
| Anonymize expired deleted accounts (internal cron) | Not started |
| Manage legal document acceptance & profile completion | Done |
| Reset password | Done |
| Manage notification preferences | Partial |

## Club

| Capability | Status |
|---|---|
| Create a club | Done |
| View club | Done |
| Update club settings | Done |
| View club stats | Not started |
| Join a club via invite | Done |
| Generate & share a public invite link | Done |
| Send a direct invite (by username or email) | Done |
| Approve or reject a pending join request | Done |
| Change member role | Done |
| Transfer club ownership | Done |
| Remove a member | Done |
| Leave a club | Done |
| Ban a member | Done |
| Dissolve and delete a club | Done |
| View & revoke a club's invites | Not started |

## Catalog

| Capability | Status |
|---|---|
| Suggest a book to a club | Done |
| View club catalog | Done |
| Remove a book from the catalog | Done |
| Search external books | Partial |
| View book details | Done |
| Mark a book as read | Done |
| Purge expired copyright-notice records (internal cron) | Not started |

## Reading Session

| Capability | Status |
|---|---|
| Start a reading round | Done |
| View current reading session | Not started |
| Track reading progress | Done |
| Mark book as finished (current round) | Done |
| Modify, complete, or cancel the current session | Not started |
| Send reading round reminders (internal cron) | Not started |

See [Reading Round Candidate Selection](Reading-Round-Candidate-Selection), [Round Conclusion](Round-Conclusion), and [Reading Round Deadlines and Reminder Emails](Reading-Round-Deadlines-and-Reminder-Emails) for the design behind this domain.

## Voting

| Capability | Status |
|---|---|
| View voting candidates | Not started |
| Set voting candidates (admin override) | Not started |
| Cast a vote | Not started |
| Tally votes and select winner | Not started |

See [Vote Tally System](Vote-Tally-System) for the design behind this domain.

## User

| Capability | Status |
|---|---|
| View own profile | Done |
| View another user's profile | Done |
| View read-books history | Done |
| Remove a book from read-books history | Not started |
| List my clubs | Not started |
| Search users (typeahead) | Not started |

## Notification

| Capability | Status |
|---|---|
| View in-app notifications | Not started |

See [Notification Emails](Notification-Emails) for the email side of this domain, which is further along.

## Tier

| Capability | Status |
|---|---|
| Account tiers & usage limits | Not started |

See [Account Tiers and Usage Limits](Account-Tiers-and-Usage-Limits) for the design behind this domain.

## Badge

| Capability | Status |
|---|---|
| Badge system & bonus badges | Partial |
| Achievement badges | Not started |

See [Badges: Bonus and Achievement](Badges-Bonus-and-Achievement) for detail.

## Dependency note

Reading Session now has round-starting in place (selection, weighting, and the curated finalize step), along with progress tracking and marking a book finished, including the auto-close that fires once every current member has finished; the rest of the domain (viewing the current session as a whole, manually completing or cancelling it, and the deadline reminder cron) and all of Voting remain unbuilt. Most of what remains in Catalog (re-eligibility's catalog-view exposure) and Notification (book-decided, voting-opens triggers) is still blocked on Voting and the rest of Reading Session. Building those out unblocks the largest share of remaining work across the rest of the product.
