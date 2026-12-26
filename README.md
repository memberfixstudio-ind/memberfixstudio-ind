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
| [WordPress Toolbox](https://github.com/memberfixstudio-ind/wordpress-toolbox) | Small, focused WordPress utilities, such as [Notice Tray](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/notice-tray) for tidying admin notices, [Session Watch](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/session-watch) for reviewing and ending user sessions, [Members Only](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/members-only) for showing blocks to chosen members, [Autoload Checkup](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/autoload-checkup) for slimming down autoloaded options, [Where Used](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/where-used) for seeing where each media file is used, [On This Page](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/on-this-page) for adding a table of contents that builds itself, and [Last Seen](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/last-seen) for finding members who have gone quiet | PHP · WordPress APIs |

## How I approach the work

- **Start with the task:** make the next action clear, including errors, empty states and keyboard use.
- **Protect the data:** check permissions server-side, make changes explicit and preserve history where it matters.
- **Test the outcome:** exercise real WordPress behavior, including failures and concurrent edits.
- **Show the boundaries:** publish install instructions, changelogs, research, tests and known limits with the code.

Open to custom WordPress plugins, Gutenberg blocks, WooCommerce troubleshooting, MemberPress and LearnDash projects.

## What I'm learning

<!-- LEARNING:START -->
- **2026-12-26:** For right-to-left sites, WordPress can load a separate stylesheet if you call `wp_style_add_data( 'handle', 'rtl', 'replace' )`, which swaps `style.css` for `style-rtl.css`; for a small plugin, a few `body.rtl` overrides that flip `left`, `right` and margins are simpler. I did that in Notice Tray, where the tray used to open on the wrong side in RTL languages.
- **2026-12-25:** Per the HTML spec, moving focus is part of a `mousedown`'s default action, so `e.preventDefault()` in a `mousedown` handler keeps focus in a search input while the later `click` still fires, which is handy for result lists and dropdowns. I used it on the Command Deck panel so clicking its footer no longer kills the arrow keys and Esc.
- **2026-12-24:** `wp_cache_get_last_changed( 'posts' )` only changes when a post is saved or deleted, so a cache keyed on it goes stale after `update_post_meta()` alone; keep your own salt in the cache group and bump it from `updated_post_meta`. I did that in Where Used, where a featured image set without saving the post still showed the old list for up to a day.
<!-- LEARNING:END -->

[All development notes](NOTES.md)

## This week

<!-- WEEKLY:START -->
**Shipped:** [Last Seen](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/last-seen) shows when each person was last on the site, not just when they last logged in, so membership and course sites can sort users by activity, list the members who have been away 90+ days and export them as CSV.

**Improved:**
- **Notice Tray:** the tray opens on the correct side on right-to-left sites.
- **Where Used:** the *Used in* list updates when a featured image changes without the post being saved.
- **Members Only:** chosen roles whose slug contains capital letters now match.
- **Command Deck:** clicking inside the palette keeps focus in the search box, and the result list has an accessible name.
- **Clear FAQ Block:** a new filter sets which HTML tags FAQ schema answers keep.
- **Member Snapshot:** progress values from filtered rows are clamped to 0-100, so the bar can't break.

**Applied from my notes:** all 7 of this week's notes went into code, for example the RTL overrides in Notice Tray, the `is_scalar()` check in Autoload Checkup and the cache salt in Where Used.
<!-- WEEKLY:END -->

## Also building

[**SahlQuote**](https://sahlquote.com) turns a contractor's bill of quantities into a draft priced quotation in Excel, in English or Arabic, for UAE building-material suppliers.

**Main stack:** WordPress · PHP · JavaScript · React · Gutenberg · WooCommerce · MemberPress · LearnDash

[MemberFix Studio](https://memberfix.studio/) · [LinkedIn](https://www.linkedin.com/in/rohan-salave-362475189/) · [SahlQuote](https://sahlquote.com)
