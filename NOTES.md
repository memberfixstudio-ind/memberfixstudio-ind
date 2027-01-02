# Notes

Things I learned while building WordPress plugins, newest first.

## Daily notes

<!-- NOTES:START -->

### 2027-01-02
The search REST endpoint only gives you a post type's slug (like `sfwd-courses`), but `get_post_types( array( 'show_in_rest' => true ), 'objects' )` returns full objects, so `$type->labels->singular_name` gives you a readable label such as "Course" to show instead. Command Deck passes that map to its script so search results read "Course" or "Membership" rather than the slug.

### 2027-01-01
A `role="progressbar"` element needs an accessible name (`aria-label` or `aria-labelledby`) plus `aria-valuenow` with `aria-valuemin`/`aria-valuemax`, and a bar that only repeats text already on screen is better marked `role="presentation"` than left as an unnamed progressbar. Member Snapshot follows that split: course bars expose their value and name, while the plan time-left bars stay decorative.

### 2026-12-31
A table with no `<caption>` has no accessible name, and an `aria-labelledby` that points at the visible heading above it gives screen reader users that name without repeating the text (WAI-ARIA says to reference a visible label when there is one). I did that for both tables in Autoload Checkup.

### 2026-12-30
A translation template is just a `.pot` file in the folder your `Domain Path` header points to, and `wp i18n make-pot . languages/my-plugin.pot` builds it from your `__()` calls and `block.json`; without one, translators have nothing to start from. I added one to Members Only, which declared `/languages` but shipped an empty folder.

### 2026-12-29
Wrapping a `scroll` handler in `requestAnimationFrame` doesn't throttle it, because animation frames fire about as often as scroll events, and MDN notes `passive` doesn't matter for `scroll` either; keep the handler cheap and only act when state changes, or use `IntersectionObserver`. I did that in On This Page, where an end-of-page check only calls `mark()` when it flips.

### 2026-12-28
Since PHP 8.0, passing an array to an internal function that expects a string, like `strip_tags( $value )`, throws a `TypeError` instead of just warning, so anything read from hand-edited or imported data needs an `is_string()` check first. I added that to the Clear FAQ Block schema code, so one malformed item is skipped instead of breaking the page.

### 2026-12-27
Calling `get_userdata()` inside a loop costs one query per user unless the cache is warm, so pass the IDs to `cache_users( $ids )` once before the loop and it loads them (and their user meta) in a single go. Session Watch does this for each page of its Signed in table, so a page of 20 people doesn't mean 20 user queries.

### 2026-12-26
For right-to-left sites, WordPress can load a separate stylesheet if you call `wp_style_add_data( 'handle', 'rtl', 'replace' )`, which swaps `style.css` for `style-rtl.css`; for a small plugin, a few `body.rtl` overrides that flip `left`, `right` and margins are simpler. I did that in Notice Tray, where the tray used to open on the wrong side in RTL languages.

### 2026-12-25
Per the HTML spec, moving focus is part of a `mousedown`'s default action, so `e.preventDefault()` in a `mousedown` handler keeps focus in a search input while the later `click` still fires, which is handy for result lists and dropdowns. I used it on the Command Deck panel so clicking its footer no longer kills the arrow keys and Esc.

### 2026-12-24
`wp_cache_get_last_changed( 'posts' )` only changes when a post is saved or deleted, so a cache keyed on it goes stale after `update_post_meta()` alone; keep your own salt in the cache group and bump it from `updated_post_meta`. I did that in Where Used, where a featured image set without saving the post still showed the old list for up to a day.

### 2026-12-23
`absint()` is just `abs( (int) $value )`, so `absint( -5 )` gives `5`, not `0`, and it has no upper limit; to keep a percentage in range, use `max( 0, min( 100, (int) $value ) )`. I did that in Member Snapshot, so a filtered row with a progress of `150` or `-5` no longer breaks the progress bar or its ARIA value.

### 2026-12-22
`wp_kses()` removes every tag and attribute you don't list, so `array( 'a' => array() )` keeps the link but drops its `href`; list `'href' => true` (it also checks the protocol), or start from `wp_kses_allowed_html( 'post' )` when you want core's list. I put the schema answer list in Clear FAQ Block behind a new `clear_faq_block_schema_allowed_html` filter, so a site can allow more tags.

### 2026-12-21
Casting a request value with `(string) $_POST['option']` raises an "Array to string conversion" warning in PHP 8 when someone sends `option[]=x`, so check `is_scalar()` before casting and treat anything else as an empty value. I added that check to the stop and restore actions in Autoload Checkup.

### 2026-12-20
`sanitize_key()` lowercases its input and strips everything outside `a-z`, `0-9`, `_` and `-`, so it silently changes a mixed-case value like a role slug created with `add_role( 'Premium', ... )`, and a later `in_array()` against the real slug never matches; use `sanitize_text_field()` when the value must be compared as stored. I fixed that in Members Only, where chosen roles with capital letters never matched.

### 2026-12-19
In forced-colors mode (Windows High Contrast) the browser sets `box-shadow` to `none`, so a highlight drawn only with an inset shadow disappears; add a real `outline` inside `@media (forced-colors: active)`, e.g. `outline: 2px solid Highlight`. I did that for the selected result and panel edge in Command Deck, whose active row used only a `box-shadow` stripe.

### 2026-12-16
`esc_url()` returns an empty string, not the original, for an empty URL or one with a protocol outside the allowed list (like `javascript:`), so `href="<?php echo esc_url( $url ); ?>"` quietly becomes a link that reloads the current page; check for an empty value and skip the link instead. I did that in Member Snapshot, where a course row with no `url` now renders without its Start/Continue button.

### 2026-12-15
A closed `<details>` hides its answer through the `::details-content` pseudo-element (`content-visibility: hidden`), so printing a FAQ gives you only the questions; inside `@media print`, set `details::details-content { content-visibility: visible; height: auto; }` to print every answer. I added that to Clear FAQ Block, where it already used `::details-content` to animate opening, and checked it in Chromium's print emulation.

### 2026-12-14
When a page has more than one `<nav>`, give each its own accessible name with `aria-label`, and leave the word "navigation" out of it because screen readers already announce the landmark, so use `aria-label="Pages"` rather than `"Pages navigation"`. I wrapped Session Watch's pagination links in a labelled `<nav>`, which were a bare `div` before.

### 2026-12-13
`wp_die()` takes `( $message, $title, $args )`, and core also accepts an integer in the title slot as the HTTP status, so `wp_die( $msg, 403 )` works, but I prefer `wp_die( $msg, '', array( 'response' => 403 ) )` because it says what it means. I nearly "fixed" Notice Tray's old call as a bug, then checked how core handles it, found it was fine and reverted.

### 2026-12-12
On multisite, `uninstall.php` runs once, so `delete_option()` only clears the site you happen to be on; loop `get_sites( array( 'fields' => 'ids', 'number' => 0 ) )` with `switch_to_blog()` and `restore_current_blog()` to clean every site. I added that loop to Autoload Checkup's `uninstall.php`, which used to leave its stopped-options list behind on every other site in a network.

### 2026-12-12
Pass `'no_found_rows' => true` and `'fields' => 'ids'` to `get_posts()` when you only need a list of IDs: it skips the extra count query used for pagination and doesn't load full post objects, and give `numberposts` a real cap instead of `-1`. I did that in Members Only's membership and course pickers, and added a `members_only_editor_choices_limit` filter so a big site can raise the 200-item cap.

### 2026-12-11
`JSON.parse()` returns whatever shape was stored, not what you expect, so data read from `localStorage` should be checked with `Array.isArray()` and `typeof` before you call `.map()` on it, because one corrupt or hand-edited value would otherwise throw every time. I did that for the Recent list in Command Deck, which now drops malformed entries instead of failing to open.

### 2026-12-10
`wp_date( $format, null )` doesn't return an empty string, it formats the current time, because the timestamp argument defaults to "now"; so a missing or `null` date from a filter or meta field quietly shows today's date, and you should check for it before formatting. I fixed this in Member Snapshot, where a custom membership row with no `expires` value was shown as "Ends on" today's date.

### 2026-12-09
A `role="radiogroup"` needs an accessible name, from `aria-label` or `aria-labelledby`, otherwise a screen reader announces the options with no hint what they choose between. I added `aria-label` to the Cards / Lines / Minimal design picker in Clear FAQ Block, which had a visible label but nothing tied to the group.

### 2026-12-08
PHP 8.4 added `array_any()`, `array_all()`, `array_find()` and `array_find_key()`, so a "does any item match?" loop becomes `array_any( $fields, fn( $f ) => false !== stripos( $f, $search ) )`. They don't exist before 8.4, so a plugin that still supports PHP 7.4, like Session Watch, can't call them without a polyfill and keeps the plain `foreach`.

### 2026-12-07
For a modal, `dialog.showModal()` on a native `<dialog>` gives you the top layer, an inert page behind it and Escape to close for free, so you don't need a hand-written focus trap; call `dialog.close()` and return focus to the button that opened it. Notice Tray's panel is a custom `role="dialog"` rather than a `<dialog>`, so today I added a small Tab/Shift+Tab loop so keyboard focus stays inside it while it's open.

`element.matches( selector )` throws a `SyntaxError` DOMException when the selector can't be parsed, and one bad item makes the whole comma-separated list invalid, so if selectors come from a filter, test them one at a time inside `try`/`catch`. I did that in Notice Tray, so an invalid selector added through `notice_tray_keep_selectors` no longer stops errors from staying on the page.

### 2026-12-05
Since WordPress 6.3 you can pass a loading strategy in the fifth argument of `wp_enqueue_script()`, e.g. `array( 'strategy' => 'defer', 'in_footer' => true )`, instead of filtering `script_loader_tag` by hand; use `async` only for scripts with no dependencies. Command Deck still enqueues in the footer without a strategy, so `defer` is something I could add there.

### 2026-12-04
Set `"textdomain"` in `block.json` and `register_block_type()` translates the block's `title`, `description` and `keywords` for you at registration, so you don't need `__()` for them in PHP; the editor strings in your JS still need `wp_set_script_translations()`. Members Only already does both, and today I wrapped one more editor string in `__()` so its "Shown to" bar can be translated.

### 2026-12-03
Since WordPress 7.0 you can register a simple block with PHP only: pass `register_block_type( 'my-plugin/card', array( 'render_callback' => $cb, 'supports' => array( 'autoRegister' => true ) ) )` and the editor shows it with a server-rendered preview, with no JavaScript or build step. It doesn't support `InnerBlocks`, so I'd only use it for output-only blocks like Member Snapshot's card, which I haven't moved over yet.

### 2026-12-02
In Windows High Contrast and other forced-colors modes the browser overrides `background-color`, so an icon drawn from background-coloured pseudo-elements can vanish; wrap the fix in `@media (forced-colors: active)` and draw it with a system colour, e.g. `background: CanvasText`. I did that for the plus/minus icon in Clear FAQ Block.

### 2026-12-01
When you add an `aria-label` to a button, keep its visible text at the start of it: WCAG 2.5.3 (Label in Name) wants the visible label inside the accessible name so speech-input users can say what they see, so `Sign out everywhere: Jane` works and `Log out Jane` does not. I did that in Session Watch, whose "Sign out everywhere" buttons all look the same in the table, so each one now names the person.

### 2026-11-30
A live region only announces if it is already in the accessibility tree when its text changes, and `hidden` or `display: none` removes it from that tree, so keep the `aria-live` element outside any container you toggle and set its `textContent` later. I moved the live region in Notice Tray out of its closable panel and into `document.body` for that reason.

### 2026-11-29
Use `wp.a11y.speak( message )` (script handle `wp-a11y`) to tell screen reader users about results that change without a page load, like a live search: it writes to a polite ARIA live region, and `'assertive'` as the second argument interrupts instead. I added it to Command Deck, which now announces the result count once typing and searching settle.

### 2026-11-28
Treat whatever `apply_filters()` returns as untrusted input: any callback can hand back a string, `null` or a negative number, so cast and clamp it at the point of use, e.g. `$days = max( 0, (int) apply_filters( 'my_plugin_days', 14, $row ) );`. I did that for the new `member_snapshot_ending_soon_days` filter in Member Snapshot, which lets a site change how early a plan is flagged "ending soon".

### 2026-11-27
A `render_block` filter can run more than once for the same block in one request, for example when something runs the content filters again, so side effects like collecting schema data should be idempotent: key the collected entries, e.g. `$items[ md5( wp_json_encode( $entry ) ) ] = $entry;`, and return `array_values( $items )`. Clear FAQ Block now does this, so a repeated render lists each question in its FAQ schema once.

### 2026-11-26
Listen for `pageshow` and check `event.persisted` when a page can be restored from the browser's back/forward cache: restored pages skip `DOMContentLoaded` and keep their JavaScript state, so a "submitted" flag set to stop double clicks leaves the button locked after Back. I added that reset to Session Watch's sign-out buttons, and passed a function to `.replace( '%s', () => name )` so a `$&` in a display name isn't read as a replacement pattern.

### 2026-11-25
`add_query_arg()` does not URL-encode the values you pass it, so encode each one yourself with `rawurlencode()`, e.g. `add_query_arg( 'redirect', rawurlencode( $back ), $url )`; an unencoded `&` or `#` in a return address will otherwise split or truncate the query string. Only the existing query string of the URL you pass in is re-encoded. Notice Tray's toggle link already does this for its return address.

### 2026-11-24
To print inline JavaScript from PHP, use `wp_print_inline_script_tag( $js, array( 'id' => 'my-data' ) )` (since WordPress 5.7) instead of echoing a `<script>` tag: it runs the attributes through the `wp_inline_script_attributes` filter, so a CSP plugin can add a nonce. Command Deck still echoes its data tag by hand with `wp_json_encode()` and `JSON_HEX_TAG`, so that is a change I could make there.

### 2026-11-23
Since WordPress 6.9, `esc_url()` and `esc_url_raw()` prepend `https://` to a schemeless URL when `'https'` is the first entry in `$protocols`, e.g. `esc_url( $url, array( 'https', 'http' ) )`; with the default list they still fall back to `http://`. I haven't needed it in Member Snapshot, whose links all come from `get_permalink()` or filters, but it is the way to handle a bare handle or domain typed into a URL field.

### 2026-11-22
Setting a block attribute from stale state is easy to get wrong: since WordPress 6.9 the `setAttributes` prop passed to a block's `Edit` component accepts an updater function, so `setAttributes( ( prev ) => ( { items: [ ...prev.items, newItem ] } ) )` always builds on the latest attributes instead of the `items` captured by your closure. I haven't switched Clear FAQ Block's handlers over yet.

### 2026-11-21
In the Interactivity API, use `data-wp-on-async--click` instead of `data-wp-on--click` when the handler does not need `event.preventDefault()` or `stopPropagation()`: the async version yields to the main thread before running your action, which helps keep Interaction to Next Paint low. If you need the event synchronously, call `yield` after reading it or use `splitTask()` for long work.

### 2026-11-20
Since WordPress 6.4, render admin notices with `wp_admin_notice( $message, array( 'type' => 'warning', 'dismissible' => true ) )` instead of hand-written `<div class="notice">` markup: core builds the classes for you, and other code can adjust every notice through the `wp_admin_notice_args` and `wp_admin_notice_markup` filters. That consistent `.notice notice-{type}` markup is also what tools like Notice Tray rely on when they sort notices by severity.

### 2026-11-19
Pass an `AbortController` signal to `wp.apiFetch( { path, signal } )` and call `controller.abort()` when the query changes, then ignore the `AbortError` in your catch handler: a debounced live search can otherwise show a slow response for an older query under the newer one. I added this to Command Deck, which now cancels pending searches when you keep typing or close the palette.

### 2026-11-18
Format a real Unix timestamp with `wp_date( $format, $timestamp )`, not `date_i18n()`: `wp_date()` converts to the site's timezone, while `date_i18n()` expects a timestamp that already has the offset added, so a UTC expiry can show a day early or late. I switched Member Snapshot's renewal, end and "member since" dates to `wp_date()`.

### 2026-11-17
A WordPress.org `readme.txt` is parsed separately from the plugin header, so keep its short description under 150 characters and set `Stable tag` to a real version number (matching the `Version:` header) rather than `trunk`. I added a `readme.txt` to Clear FAQ Block with those fields checked.

### 2026-11-16
When a plugin stores per-user settings, add an `uninstall.php` that calls `delete_metadata( 'user', 0, $meta_key, '', true )`: the last argument deletes that key for every user in one query instead of looping over users. I added it to Notice Tray so its saved "tray off" choice does not outlive the plugin.

### 2026-11-15
`KeyboardEvent.isComposing` (plus `keyCode === 229` for Safari) tells you an IME is mid-composition, so a keydown handler should return early or Enter will fire your action while someone is still confirming a Japanese or Chinese word. I added that guard to Command Deck's result list.

### 2026-11-14
Since WordPress 6.8, `wp_register_block_types_from_metadata_collection( __DIR__ . '/build', __DIR__ . '/build/blocks-manifest.php' )` registers every block from one cached manifest instead of reading each `block.json` from disk; `wp-scripts build --blocks-manifest` generates the file, and 6.7 sites can fall back to `wp_register_block_metadata_collection()`. It matters most for plugins that ship many blocks.

### 2026-11-13
An approval must refer to the answers actually reviewed. Client Brief Desk combines version checks and a transaction with preserved question-and-answer snapshots. The browser test opens two tabs, rejects the stale save and verifies that its draft survives loading the newer version.

Hook `load_plugin_textdomain()` on `init`, not `plugins_loaded`: since WordPress 6.7, translating a string before `init` triggers a `_load_textdomain_just_in_time` notice. I added it to Command Deck that way, with a `Domain Path` header pointing at `/languages`.

### 2026-11-12
WooCommerce’s permission regeneration can erase download history. Access Ledger instead changes one verified email field inside a transaction, with a conditional write and an audit record. A separate-process test checks that a concurrent download still consumes its allowance correctly.

### 2026-11-11
`php -l` only checks syntax for the PHP version running it, so a plugin that declares `Requires PHP: 7.4` should lint on 7.4 as well as 8.x: newer syntax like `match` or the `?->` nullsafe operator passes on 8.x and fails on 7.4. I added a GitHub Actions matrix (7.4, 8.1, 8.3) to Member Snapshot for exactly this.

### 2026-11-10
Use `WP_HTML_Tag_Processor` instead of regex when you change a block's rendered HTML: `next_tag( 'details' )`, then `set_attribute( 'name', $group )`, then `get_updated_html()`. `set_attribute()` replaces an existing attribute instead of duplicating it, and Clear FAQ Block uses this to give each accordion its own group name.

### 2026-11-09
`esc_url_raw()` is the right sanitizer for a URL you store or hand to JavaScript, and it strips protocols like `javascript:` because they aren't in `wp_allowed_protocols()`. I added it to Command Deck, so actions from its `command_deck_actions` filter can't open a script URL.

### 2026-11-08
PHP strings and block editor strings are translated separately: `load_plugin_textdomain()` covers PHP, but JS needs `wp_set_script_translations( $handle, $domain, $path )` plus JSON files from `wp i18n make-json`. I added both to Member Snapshot so its card and sidebar controls can be translated.

### 2026-11-08
`<details>` elements that share a `name` attribute act as an accordion: opening one closes the others, with no JavaScript. I used it in Clear FAQ Block, giving each block its own name so two FAQs on a page don't interfere.
<!-- NOTES:END -->

## Weekly recaps

<!-- RECAPS:START -->
### Week of 2026-12-28
**Shipped:** [Cron Checkup](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/cron-checkup) lists every scheduled WP-Cron event with the plugin it comes from and whether it ran on time, so you can run a missed event now or remove the ones left behind by old plugins, instead of guessing from Site Health's one-line "A scheduled event has failed" warning.

**Improved:**
- **Session Watch:** the screen says when it is filtered to one person and links back to everyone.
- **On This Page:** the last section is marked as current at the end of the page, and the scroll handler dropped a needless animation-frame throttle.
- **Autoload Checkup:** both tables are named by their headings for screen readers.
- **Clear FAQ Block:** malformed items are skipped when building the FAQ schema.
- **Member Snapshot:** progress bars stay visible in Windows High Contrast mode.
- **Command Deck:** a recently used action is no longer listed twice when the palette opens.

**Applied from my notes:** 4 of this week's 7 notes went into code, for example the `is_string()` check in Clear FAQ Block, the `.pot` translation template in Members Only and the `aria-labelledby` table names in Autoload Checkup.

### Week of 2026-12-21
**Shipped:** [Last Seen](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/last-seen) shows when each person was last on the site, not just when they last logged in, so membership and course sites can sort users by activity, list the members who have been away 90+ days and export them as CSV.

**Improved:**
- **Notice Tray:** the tray opens on the correct side on right-to-left sites.
- **Where Used:** the *Used in* list updates when a featured image changes without the post being saved.
- **Members Only:** chosen roles whose slug contains capital letters now match.
- **Command Deck:** clicking inside the palette keeps focus in the search box, and the result list has an accessible name.
- **Clear FAQ Block:** a new filter sets which HTML tags FAQ schema answers keep.
- **Member Snapshot:** progress values from filtered rows are clamped to 0-100, so the bar can't break.

**Applied from my notes:** all 7 of this week's notes went into code, for example the RTL overrides in Notice Tray, the `is_scalar()` check in Autoload Checkup and the cache salt in Where Used.

### Week of 2026-12-14
**Shipped:** [On This Page](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/on-this-page) is a table of contents block for long posts, guides and lessons. It lists the page's headings as links, adds any missing anchors, stays in sync as you edit and highlights the section being read, so you no longer need a hand-kept list of links or a large TOC plugin.

**Improved:**
- **Command Deck:** search results show readable post type names, the palette script loads with `defer`, and the active result stays visible in Windows High Contrast mode.
- **Session Watch:** the pagination is now a labelled navigation landmark.
- **Clear FAQ Block:** printing a page now prints every answer, including the closed ones.
- **Member Snapshot:** a course row with no link no longer shows a button that reloads the page.

**Applied from my notes:** 4 of this week's 5 notes went into code, for example the forced-colors outline in Command Deck, the `::details-content` print rule in Clear FAQ Block and the empty-URL check in Member Snapshot.

### Week of 2026-12-07
**Shipped:** [Where Used](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/where-used) shows where each image and file in the Media Library is used (posts, pages, templates, featured images, the site icon and the logo), so you can replace or delete a file without leaving a broken image behind. *Delete Permanently* also warns when a file is still in use.

**Improved:**
- **Notice Tray:** keyboard focus stays inside the open tray, and an invalid filtered selector no longer breaks the built-in ones.
- **Autoload Checkup:** deleting it on multisite now clears its stopped-options list on every site.
- **Members Only:** a new filter sets how many memberships and courses the sidebar lists.
- **Command Deck:** malformed entries in the Recent list are dropped instead of breaking the palette.
- **Member Snapshot:** a custom membership row with no end date no longer shows today's date.
- **Clear FAQ Block:** the design picker is labelled for screen readers.

**Applied from my notes:** 6 of this week's 7 notes went into code. Examples are the multisite `uninstall.php` loop in Autoload Checkup, `localStorage` validation in Command Deck, and the `wp_date()` null check in Member Snapshot.

### Week of 2026-11-30
This week I shipped [Autoload Checkup](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/autoload-checkup), which adds **Tools → Autoload Checkup** so site owners can see which options are behind Site Health's "Autoloaded options could affect performance" warning and which plugin likely left them, then stop autoloading the ones they choose with one-click undo and without deleting anything. Command Deck now announces its result count to screen readers and gives actions added through its filter a default group, Notice Tray announces count changes while its tray is closed, Session Watch's "Sign out everywhere" buttons name each person, Clear FAQ Block's icon stays visible in Windows High Contrast mode, Member Snapshot sanitizes rows returned by its filters, and Members Only's editor bar reads "Members of ..." for MemberPress audiences. Six of this week's seven notes went into code: `wp.a11y.speak()` in Command Deck, moving the live region out of the hidden panel in Notice Tray, visible text first in `aria-label` in Session Watch (and Autoload Checkup's buttons), forced-colors styles in Clear FAQ Block (and Autoload Checkup's size bars), a translatable editor string in Members Only, and the `defer` loading strategy in Autoload Checkup.

### Week of 2026-11-23
This week I shipped [Members Only](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/members-only), a block that shows the blocks inside it only to signed-in or signed-out visitors, chosen roles, MemberPress members or LearnDash students, because WordPress's own block visibility can hide a block but can't tell who is signed in. Clear FAQ Block's paste import no longer trims questions that start with "A-" or "A.", Member Snapshot shows a fallback title for untitled memberships and courses and gained a `member_snapshot_ending_soon_days` filter, Session Watch's buttons unlock again after a Back-button restore, and Command Deck got a CI workflow that checks its PHP and JavaScript syntax. Three of this week's seven notes went into code: the `pageshow` reset in Session Watch, idempotent FAQ schema collection in Clear FAQ Block, and casting filtered values in Member Snapshot (and in Members Only's own filters).

### Week of 2026-11-16
This week I shipped [Session Watch](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/session-watch), which adds **Users → Signed in** so admins can see every active session with its device, IP address and login time, spot accounts signed in from several IP addresses, and sign out one device, one person or everyone else. Command Deck now ignores Enter while an IME composition is in progress and cancels pending searches when you keep typing, Member Snapshot shows card dates in the site timezone, Notice Tray removes its user meta on uninstall, Clear FAQ Block and Notice Tray gained WordPress.org-format `readme.txt` files, and every toolbox plugin is now linted on PHP 7.4, 8.1 and 8.3. Six of this week's seven notes went into code: the IME guard and `AbortController` in Command Deck, `wp_date()` in Member Snapshot (and Session Watch), `delete_metadata()` on uninstall in Notice Tray, the `readme.txt` fields in Clear FAQ Block, and `wp_admin_notice()` for Session Watch's result messages.

### Week of 2026-11-09
This week I shipped [Notice Tray](https://github.com/memberfixstudio-ind/wordpress-toolbox/tree/main/notice-tray), a small plugin that moves the pile of plugin and theme notices off the top of every wp-admin screen into a tray in the admin bar, while errors and "Settings saved" messages stay on the page. Command Deck now validates actions from its filter and loads its translations on `init`, Clear FAQ Block and Member Snapshot load their PHP and block editor translations, and both gained CI workflows that lint the PHP (Member Snapshot on 7.4, 8.1 and 8.3). Three of this week's notes went straight into code: `esc_url_raw()` for filtered URLs and `load_plugin_textdomain()` on `init` in Command Deck, and the multi-version PHP lint matrix in Member Snapshot.

### Week of 2026-11-09
Released Access Ledger and its v1.1 reporting update, then Client Brief Desk for text-based client intake and review. Added real WordPress integration tests, browser journeys, release ZIPs, changelogs and public engineering case studies. Research documents existing competing tools.

### Week of 2026-11-02
Released three plugins: Command Deck, Clear FAQ Block and Member Snapshot.
<!-- RECAPS:END -->
