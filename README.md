![Rohan Salave — Useful WordPress software](assets/header.svg)

# WordPress developer: custom plugins, Gutenberg blocks, MemberPress/LearnDash

I'm Rohan Salave, the developer behind [MemberFix Studio](https://memberfix.studio/). I build WordPress tools that make everyday work easier: clear interfaces, careful integrations and tests against real WordPress behavior. My open-source projects show the code, the tradeoffs and the release evidence.

[Discuss a WordPress project on LinkedIn](https://www.linkedin.com/in/rohan-salave-362475189/) · [Browse the repositories](https://github.com/memberfixstudio-ind?tab=repositories)

## Open-source WordPress plugins you can install

### Client Brief Desk · WordPress client intake and approvals

**Get the client details you need before the work begins.** A private workspace for project briefs: useful question presets, saved drafts, revision requests and approval of an exact submission. Clients see their own work; staff notes stay private. Conflicting edits preserve the draft instead of silently overwriting it.

[![Client Brief Desk workspace with fictional demo records](https://raw.githubusercontent.com/memberfixstudio-ind/client-brief-desk/main/docs/dashboard.png)](https://github.com/memberfixstudio-ind/client-brief-desk)

[Install v1.0](https://github.com/memberfixstudio-ind/client-brief-desk/releases/latest) · [Source](https://github.com/memberfixstudio-ind/client-brief-desk) · [Engineering case study](case-studies/client-brief-desk.md) · [Tests and limits](https://github.com/memberfixstudio-ind/client-brief-desk/blob/main/docs/VALIDATION.md)

### Access Ledger · investigate failed WooCommerce downloads

**A customer paid. Their download fails. Find the reason before changing their access.** Diagnose orders, scan for problems, preview a verified email correction and keep an audit trail with guarded undo. **v1.1** adds older findings, clear search scope and spreadsheet-safe CSV export.

[![Access Ledger support workspace](https://raw.githubusercontent.com/memberfixstudio-ind/access-ledger/main/docs/dashboard.png)](https://github.com/memberfixstudio-ind/access-ledger)

[Install v1.1](https://github.com/memberfixstudio-ind/access-ledger/releases/latest) · [Source](https://github.com/memberfixstudio-ind/access-ledger) · [Engineering case study](case-studies/access-ledger.md) · [Tests and limits](https://github.com/memberfixstudio-ind/access-ledger/blob/main/docs/VALIDATION.md)

### Focused tools

| Project | Useful for | Built with |
| --- | --- | --- |
| [Command Deck](https://github.com/memberfixstudio-ind/command-deck) | Find admin screens and content with forgiving keyboard search | WordPress REST API · JavaScript |
| [Clear FAQ Block](https://github.com/memberfixstudio-ind/clear-faq-block) | Paste and edit an FAQ; publish native accordions without front-end JavaScript | `block.json` · React · PHP |
| [Member Snapshot](https://github.com/memberfixstudio-ind/member-snapshot) | Show membership plans and course progress in one card | MemberPress · LearnDash · block/shortcode |
| [WordPress Toolbox](https://github.com/memberfixstudio-ind/wordpress-toolbox) | Small, focused WordPress utilities, such as [Notice Tray](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/notice-tray) for tidying admin notices, [Session Watch](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/session-watch) for reviewing and ending user sessions, [Members Only](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/members-only) for showing blocks to chosen members, [Autoload Checkup](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/autoload-checkup) for slimming down autoloaded options, [Where Used](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/where-used) for seeing where each media file is used, [On This Page](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/on-this-page) for adding a table of contents that builds itself, [Last Seen](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/last-seen) for finding members who have gone quiet, and [Cron Checkup](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/cron-checkup) for fixing missed and leftover scheduled events | PHP · WordPress APIs |

## How I approach the work

- **Start with the task:** make the next action clear, including errors, empty states and keyboard use.
- **Protect the data:** check permissions server-side, make changes explicit and preserve history where it matters.
- **Test the outcome:** exercise real WordPress behavior, including failures and concurrent edits.
- **Show the boundaries:** publish install instructions, changelogs, research, tests and known limits with the code.

Open to custom WordPress plugins, Gutenberg blocks, WooCommerce troubleshooting, MemberPress and LearnDash projects.

## What I'm learning

<!-- LEARNING:START -->
- **2027-01-02:** The search REST endpoint only gives you a post type's slug (like `sfwd-courses`), but `get_post_types( array( 'show_in_rest' => true ), 'objects' )` returns full objects, so `$type->labels->singular_name` gives you a readable label such as "Course" to show instead. Command Deck passes that map to its script so search results read "Course" or "Membership" rather than the slug.
- **2027-01-01:** A `role="progressbar"` element needs an accessible name (`aria-label` or `aria-labelledby`) plus `aria-valuenow` with `aria-valuemin`/`aria-valuemax`, and a bar that only repeats text already on screen is better marked `role="presentation"` than left as an unnamed progressbar. Member Snapshot follows that split: course bars expose their value and name, while the plan time-left bars stay decorative.
- **2026-12-31:** A table with no `<caption>` has no accessible name, and an `aria-labelledby` that points at the visible heading above it gives screen reader users that name without repeating the text (WAI-ARIA says to reference a visible label when there is one). I did that for both tables in Autoload Checkup.
<!-- LEARNING:END -->

[All development notes](NOTES.md)

## This week

<!-- WEEKLY:START -->
**Shipped:** [Cron Checkup](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/cron-checkup) lists every scheduled WP-Cron event with the plugin it comes from and whether it ran on time, so you can run a missed event now or remove the ones left behind by old plugins, instead of guessing from Site Health's one-line "A scheduled event has failed" warning.

**Improved:**
- **Session Watch:** the screen says when it is filtered to one person and links back to everyone.
- **On This Page:** the last section is marked as current at the end of the page, and the scroll handler dropped a needless animation-frame throttle.
- **Autoload Checkup:** both tables are named by their headings for screen readers.
- **Clear FAQ Block:** malformed items are skipped when building the FAQ schema.
- **Member Snapshot:** progress bars stay visible in Windows High Contrast mode.
- **Command Deck:** a recently used action is no longer listed twice when the palette opens.

**Applied from my notes:** 4 of this week's 7 notes went into code, for example the `is_string()` check in Clear FAQ Block, the `.pot` translation template in Members Only and the `aria-labelledby` table names in Autoload Checkup.
<!-- WEEKLY:END -->

## Also building

[**SahlQuote**](https://sahlquote.com) turns a contractor's bill of quantities into a draft priced quotation in Excel, in English or Arabic, for UAE building-material suppliers.

**Main stack:** WordPress · PHP · JavaScript · React · Gutenberg · WooCommerce · MemberPress · LearnDash

[MemberFix Studio](https://memberfix.studio/) · [LinkedIn](https://www.linkedin.com/in/rohan-salave-362475189/) · [SahlQuote](https://sahlquote.com)
