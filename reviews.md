# Player and team review requests

ProClubStats now has two public entry points for a deeper, human-authored review:

- **Team review:** a captain or team representative can inspect the scope of a match-based review and open a two-page sample report.
- **Player review:** a player or manager can request a season and selected-match review. The page shows an anonymised positional-comparison example and explains the intended deliverable.

Both pages are available in English and Russian. Entry points are available from the Analytics area and from relevant team and player views.

## What the workflow does

The pages explain the review scope before a request is made. The player form requires an ACF nickname; the requester can optionally add a focus and matches or comparison targets. When opened from a player profile, the nickname is prefilled and can be edited. The team and player pages use the existing product navigation and presentation components.

The final step opens an editable message draft in an external messaging client. The visitor reviews and sends it themselves. This is a request handoff, not an in-product order, payment, booking or case-management system.

## Evidence and verification

The merged implementation is documented in [private product delivery PR #1572](https://github.com/strbje/virtual-football-stats/pull/1572); this link is retained here only as an internal source reference and is not part of the public portfolio content.

The merged PR records 10/10 browser scenarios passing at 390px and 1440px across English and Russian. Tests cover navigation between the Analytics area and review pages, sample PDF availability, editable request drafts, both requester types, nickname prefill and editing, and optional text containing non-ASCII and special characters.

The PR also records earlier checks for the team-review implementation: type checking, production build, targeted tests and four browser checks. The combined merged change did not receive a new full production build, and the player-profile entry point was verified by code inspection rather than a fresh end-to-end browser run. These limits should not be read as a deployment or production-usage claim.

## Metric example: interpretation

The player-review page includes a season 27 Premier League centre-back comparison example. Its stated reference group is 40 centre-backs with at least 10 appearances, over rounds 1–19. The displayed measures include aerial-duel win share, defensive-duel win share and pass accuracy. A defensive duel is defined in the page copy as a one-on-one against an opponent in possession; the displayed percentage is the share won.

The example is a product preview, not a claim about a named player's performance or a validated causal explanation. The public page does not claim that a review improves match outcomes.

## Scope boundaries

- Review content is prepared by a person; the page does not generate an automated coaching verdict.
- No request database, payment integration, automated fulfilment or persistent order status was added.
- The request draft is not sent automatically; the visitor must review and send it.
- A sample report demonstrates format and depth, not a guarantee that every requested match has usable footage or complete statistics.
