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
| [WordPress Toolbox](https://github.com/memberfixstudio-ind/wordpress-toolbox) | Small, focused WordPress utilities, such as [Notice Tray](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/notice-tray) for tidying admin notices, [Session Watch](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/session-watch) for reviewing and ending user sessions, [Members Only](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/members-only) for showing blocks to chosen members, and [Autoload Checkup](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/autoload-checkup) for slimming down autoloaded options | PHP · WordPress APIs |

## How I approach the work

- **Start with the task:** make the next action clear, including errors, empty states and keyboard use.
- **Protect the data:** check permissions server-side, make changes explicit and preserve history where it matters.
- **Test the outcome:** exercise real WordPress behavior, including failures and concurrent edits.
- **Show the boundaries:** publish install instructions, changelogs, research, tests and known limits with the code.

Open to custom WordPress plugins, Gutenberg blocks, WooCommerce troubleshooting, MemberPress and LearnDash projects.

## What I'm learning

<!-- LEARNING:START -->
- **2026-12-12:** Pass `'no_found_rows' => true` and `'fields' => 'ids'` to `get_posts()` when you only need a list of IDs: it skips the extra count query used for pagination and doesn't load full post objects, and give `numberposts` a real cap instead of `-1`. I did that in Members Only's membership and course pickers, and added a `members_only_editor_choices_limit` filter so a big site can raise the 200-item cap.
- **2026-12-11:** `JSON.parse()` returns whatever shape was stored, not what you expect, so data read from `localStorage` should be checked with `Array.isArray()` and `typeof` before you call `.map()` on it, because one corrupt or hand-edited value would otherwise throw every time. I did that for the Recent list in Command Deck, which now drops malformed entries instead of failing to open.
- **2026-12-10:** `wp_date( $format, null )` doesn't return an empty string, it formats the current time, because the timestamp argument defaults to "now"; so a missing or `null` date from a filter or meta field quietly shows today's date, and you should check for it before formatting. I fixed this in Member Snapshot, where a custom membership row with no `expires` value was shown as "Ends on" today's date.
<!-- LEARNING:END -->

[All development notes](NOTES.md)

## This week

<!-- WEEKLY:START -->
**Shipped:** [Autoload Checkup](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/autoload-checkup) shows which options trigger Site Health's "Autoloaded options could affect performance" warning and which plugin likely left them. You can then stop autoloading the ones you choose, with one-click undo and nothing deleted.

**Improved:**
- **Command Deck:** announces its result count to screen readers, and actions added through its filter now get a default group.
- **Notice Tray:** announces count changes while the tray is closed.
- **Session Watch:** each "Sign out everywhere" button now names the person it signs out.
- **Clear FAQ Block:** the icon stays visible in Windows High Contrast mode.
- **Member Snapshot:** sanitizes rows returned by its filters.
- **Members Only:** the editor bar reads "Members of …" for MemberPress audiences.

**Applied from my notes:** 6 of this week's 7 notes went into code. Examples are `wp.a11y.speak()` in Command Deck, forced-colors styles in Clear FAQ Block, and the `defer` loading strategy in Autoload Checkup.
<!-- WEEKLY:END -->

## Also building

[**SahlQuote**](https://sahlquote.com) turns a contractor's bill of quantities into a draft priced quotation in Excel, in English or Arabic, for UAE building-material suppliers.

**Main stack:** WordPress · PHP · JavaScript · React · Gutenberg · WooCommerce · MemberPress · LearnDash

[MemberFix Studio](https://memberfix.studio/) · [LinkedIn](https://www.linkedin.com/in/rohan-salave-362475189/) · [SahlQuote](https://sahlquote.com)
