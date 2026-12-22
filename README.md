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
| [WordPress Toolbox](https://github.com/memberfixstudio-ind/wordpress-toolbox) | Small, focused WordPress utilities, such as [Notice Tray](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/notice-tray) for tidying admin notices, [Session Watch](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/session-watch) for reviewing and ending user sessions, [Members Only](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/members-only) for showing blocks to chosen members, [Autoload Checkup](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/autoload-checkup) for slimming down autoloaded options, [Where Used](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/where-used) for seeing where each media file is used, and [On This Page](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/on-this-page) for adding a table of contents that builds itself | PHP · WordPress APIs |

## How I approach the work

- **Start with the task:** make the next action clear, including errors, empty states and keyboard use.
- **Protect the data:** check permissions server-side, make changes explicit and preserve history where it matters.
- **Test the outcome:** exercise real WordPress behavior, including failures and concurrent edits.
- **Show the boundaries:** publish install instructions, changelogs, research, tests and known limits with the code.

Open to custom WordPress plugins, Gutenberg blocks, WooCommerce troubleshooting, MemberPress and LearnDash projects.

## What I'm learning

<!-- LEARNING:START -->
- **2026-12-22:** `wp_kses()` removes every tag and attribute you don't list, so `array( 'a' => array() )` keeps the link but drops its `href`; list `'href' => true` (it also checks the protocol), or start from `wp_kses_allowed_html( 'post' )` when you want core's list. I put the schema answer list in Clear FAQ Block behind a new `clear_faq_block_schema_allowed_html` filter, so a site can allow more tags.
- **2026-12-21:** Casting a request value with `(string) $_POST['option']` raises an "Array to string conversion" warning in PHP 8 when someone sends `option[]=x`, so check `is_scalar()` before casting and treat anything else as an empty value. I added that check to the stop and restore actions in Autoload Checkup.
- **2026-12-20:** `sanitize_key()` lowercases its input and strips everything outside `a-z`, `0-9`, `_` and `-`, so it silently changes a mixed-case value like a role slug created with `add_role( 'Premium', ... )`, and a later `in_array()` against the real slug never matches; use `sanitize_text_field()` when the value must be compared as stored. I fixed that in Members Only, where chosen roles with capital letters never matched.
<!-- LEARNING:END -->

[All development notes](NOTES.md)

## This week

<!-- WEEKLY:START -->
**Shipped:** [On This Page](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/on-this-page) is a table of contents block for long posts, guides and lessons. It lists the page's headings as links, adds any missing anchors, stays in sync as you edit and highlights the section being read, so you no longer need a hand-kept list of links or a large TOC plugin.

**Improved:**
- **Command Deck:** search results show readable post type names, the palette script loads with `defer`, and the active result stays visible in Windows High Contrast mode.
- **Session Watch:** the pagination is now a labelled navigation landmark.
- **Clear FAQ Block:** printing a page now prints every answer, including the closed ones.
- **Member Snapshot:** a course row with no link no longer shows a button that reloads the page.

**Applied from my notes:** 4 of this week's 5 notes went into code, for example the forced-colors outline in Command Deck, the `::details-content` print rule in Clear FAQ Block and the empty-URL check in Member Snapshot.
<!-- WEEKLY:END -->

## Also building

[**SahlQuote**](https://sahlquote.com) turns a contractor's bill of quantities into a draft priced quotation in Excel, in English or Arabic, for UAE building-material suppliers.

**Main stack:** WordPress · PHP · JavaScript · React · Gutenberg · WooCommerce · MemberPress · LearnDash

[MemberFix Studio](https://memberfix.studio/) · [LinkedIn](https://www.linkedin.com/in/rohan-salave-362475189/) · [SahlQuote](https://sahlquote.com)
