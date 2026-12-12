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
| [WordPress Toolbox](https://github.com/memberfixstudio-ind/wordpress-toolbox) | Small, focused WordPress utilities, such as [Notice Tray](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/notice-tray) for tidying admin notices, [Session Watch](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/session-watch) for reviewing and ending user sessions, [Members Only](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/members-only) for showing blocks to chosen members, [Autoload Checkup](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/autoload-checkup) for slimming down autoloaded options, and [Where Used](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/where-used) for seeing where each media file is used | PHP · WordPress APIs |

## How I approach the work

- **Start with the task:** make the next action clear, including errors, empty states and keyboard use.
- **Protect the data:** check permissions server-side, make changes explicit and preserve history where it matters.
- **Test the outcome:** exercise real WordPress behavior, including failures and concurrent edits.
- **Show the boundaries:** publish install instructions, changelogs, research, tests and known limits with the code.

Open to custom WordPress plugins, Gutenberg blocks, WooCommerce troubleshooting, MemberPress and LearnDash projects.

## What I'm learning

<!-- LEARNING:START -->
- **2026-12-12:** On multisite, `uninstall.php` runs once, so `delete_option()` only clears the site you happen to be on; loop `get_sites( array( 'fields' => 'ids', 'number' => 0 ) )` with `switch_to_blog()` and `restore_current_blog()` to clean every site. I added that loop to Autoload Checkup's `uninstall.php`, which used to leave its stopped-options list behind on every other site in a network.
- **2026-12-12:** Pass `'no_found_rows' => true` and `'fields' => 'ids'` to `get_posts()` when you only need a list of IDs: it skips the extra count query used for pagination and doesn't load full post objects, and give `numberposts` a real cap instead of `-1`. I did that in Members Only's membership and course pickers, and added a `members_only_editor_choices_limit` filter so a big site can raise the 200-item cap.
- **2026-12-11:** `JSON.parse()` returns whatever shape was stored, not what you expect, so data read from `localStorage` should be checked with `Array.isArray()` and `typeof` before you call `.map()` on it, because one corrupt or hand-edited value would otherwise throw every time. I did that for the Recent list in Command Deck, which now drops malformed entries instead of failing to open.
<!-- LEARNING:END -->

[All development notes](NOTES.md)

## This week

<!-- WEEKLY:START -->
**Shipped:** [Where Used](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/where-used) shows where each image and file in the Media Library is used (posts, pages, templates, featured images, the site icon and the logo), so you can replace or delete a file without leaving a broken image behind. *Delete Permanently* also warns when a file is still in use.

**Improved:**
- **Notice Tray:** keyboard focus stays inside the open tray, and an invalid filtered selector no longer breaks the built-in ones.
- **Autoload Checkup:** deleting it on multisite now clears its stopped-options list on every site.
- **Members Only:** a new filter sets how many memberships and courses the sidebar lists.
- **Command Deck:** malformed entries in the Recent list are dropped instead of breaking the palette.
- **Member Snapshot:** a custom membership row with no end date no longer shows today's date.
- **Clear FAQ Block:** the design picker is labelled for screen readers.

**Applied from my notes:** 6 of this week's 7 notes went into code. Examples are the multisite `uninstall.php` loop in Autoload Checkup, `localStorage` validation in Command Deck, and the `wp_date()` null check in Member Snapshot.
<!-- WEEKLY:END -->

## Also building

[**SahlQuote**](https://sahlquote.com) turns a contractor's bill of quantities into a draft priced quotation in Excel, in English or Arabic, for UAE building-material suppliers.

**Main stack:** WordPress · PHP · JavaScript · React · Gutenberg · WooCommerce · MemberPress · LearnDash

[MemberFix Studio](https://memberfix.studio/) · [LinkedIn](https://www.linkedin.com/in/rohan-salave-362475189/) · [SahlQuote](https://sahlquote.com)
