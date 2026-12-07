# ProClubStats

**Player analytics and community competitions for EA SPORTS FC Clubs 11v11.** Built and owned by Viktor Rendov since September 2025.

A captain choosing a central midfielder needs to know what that player does with the ball and how often the team relies on them defensively. A season total or a goals leaderboard answers only part of that question. ProClubStats brings match history, positional comparisons and league context together. Players can also build Fantasy squads from the same competitions or register for a community draft.

[Open ProClubStats](https://proclubstats.ru) · [See the interface](gallery.md) · [Team and player reviews](reviews.md) · [Read the product cases](https://github.com/strbje/product-case-studies)

![English ProClubStats home screen with player and team search](media/home-en.png)

## Who uses it

| Audience | Decision or task |
| --- | --- |
| Players | Review a match, follow a season and see how performance compares with players in a similar role. |
| Captains | Compare candidates, look beyond scoring totals and decide which players to watch. |
| Community organizers | Run drafts, publish results and review match statistics before they feed competitions. |
| Fantasy managers | Select eligible players before a deadline, follow the real competition and see how the squad earned its points. |

## What the product supports

| Area | Player or operator experience | Scope |
| --- | --- | --- |
| Match history and scouting | Explore player and team profiles, compare roles, inspect statistical coverage and review modelled player valuations. | Implemented. A valuation is an estimate within the model. |
| Season Power Ranking | Browse rankings by league and position, see movement between published snapshots and inspect the components of a player's score. | Implemented. Eligibility depends on appearances relative to the team's schedule. |
| Fantasy | Build and confirm squads, follow rounds and scoring, review a personal recap and use player cards in squad-building challenges. | Implemented. Rounds, deadlines and eligible positions affect settlement. |
| Drafts | Register players, assign captains, make picks in a live session and record results used for draft ratings. | Implemented. Registration, selection and final results are distinct stages. |
| EA Global | Collect available EA club matches and player events for supported streams and review club history. | Implemented collector with limited club and edition coverage. Collection can pause when the provider is unavailable. |
| Video OCR | Extract candidate values from match video, associate them with a match and show the evidence to a reviewer. | Operator pilot. An unreadable field or ambiguous player match needs human review. |
| Statistics automation | Synchronize match records, aggregate results and refresh eligible views from confirmed data. | Implemented workflows. Coverage varies by season and competition. |

## Decisions I own

**Compare players within a meaningful group.** Scouting uses role-specific profiles, sample coverage and a published methodology. A goalkeeper and a striker need different evidence. Even within midfield, distribution and defensive work can carry different weight. I chose to expose component scores so that a captain can inspect the basis for a recommendation.

**Make a season ranking explainable.** Eligibility requires appearances in the role equivalent to at least 70% of the team's matches in scope. This limits the influence of a short hot streak, while excluding some players who rotate across positions. A published snapshot makes changes in rank traceable. [Read the ranking case](https://github.com/strbje/product-case-studies/blob/main/cases/power-ranking.md).

**Protect competition decisions made before a deadline.** A Fantasy round ties squad eligibility to a defined moment. The recap shows how confirmed results translated into squad points. This matters when an organizer corrects a match or updates a player's role. [Read the Fantasy case](https://github.com/strbje/product-case-studies/blob/main/cases/fantasy.md).

**Keep a reviewer in the video workflow.** A frame can be legible while the player identity is ambiguous. OCR produces proposed observations with source evidence. Review and confirmation are separate steps. We have no measured end-to-end time saving to report for the pilot.

## Product ownership and delivery

I set priorities, design competition rules, define metrics, review screens and make release decisions. AI tools assist implementation and review. For a change that touches a deadline, for example, my acceptance criteria cover a squad confirmed before the deadline, a late submission and a result corrected afterwards.

Historical match records form a read-only source for the application. A separate application store owns squads, drafts, published snapshots and review state. Analytics turns eligible observations into comparable metrics. The web interface reads those results. Provider collection and video processing have separate failure and review paths.

Each change goes through a scoped pull request. Routine changes use local checks. Higher-risk changes can add targeted hosted CI and browser scenarios for the affected workflow. Eligible merges build a release image, and deployment is a separate operator action. A browser screenshot demonstrates the visible state of its fixture. An authenticated workflow, persisted transaction or live deployment requires its own verification.

## Audience and measurement

| Measure | Period and interpretation |
| --- | --- |
| About 70 daily active users | Owner estimate for November 2026. The analytics event, identity rule and averaging window are unavailable for independent verification. |
| About 200 Fantasy participants | Owner's historical estimate across the first two seasons. Cross-season deduplication is unverified. |
| About 85% returned for season two | Owner's estimate of the share of first-season participants who returned. The original cohort counts and activity threshold are unavailable. |
| About 30 referral participants | Historical owner estimate of participants attributed to referrals. The attribution window and overlap with other acquisition routes are unverified. |

These figures describe the owner’s historical observations. They do not establish which feature caused a player to return. [Publication and review process](maintenance.md).
