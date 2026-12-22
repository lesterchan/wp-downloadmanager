---
paths:
  - "src/**"
  - "includes/class-wp-downloadmanager-blocks.php"
  - "includes/class-wp-downloadmanager-command.php"
  - "includes/class-wp-downloadmanager-download.php"
  - "includes/class-wp-downloadmanager-display.php"
---

# Blocks and WP-CLI

## The blocks

`wp-downloadmanager/download` and `wp-downloadmanager/page-download`, registered
by `WP_DownloadManager_Blocks` from the metadata `bin/build` compiles out of
`src/` into `build/`. **`build/` is generated and gitignored**, so a checkout
that has never been built registers no blocks; `bin/test.sh` and
`bin/test-e2e.sh` build first.

**Three shortcodes, two blocks, and that is not an oversight.**
`[page_download]` and `[page_downloads]` are both registered to
`page_shortcode()`, which takes `$atts` and never the tag, so it cannot tell
which invoked it: identical output, identical single `category` attribute. The
singular is canonical -- it is what this README documents and what the tests
call the listing -- and the plural is an alias that **stays registered and
supported** while getting no block of its own.

**The blocks wrap the shortcodes and never replace them**, and both entry points
meet at `WP_DownloadManager_Display::render_download()` and `downloads_page()`.
**Neither calls the other**; the block does not run `do_shortcode()`.

**`render_download()` exists because the shortcode compared a string to an
integer.** `download_shortcode()` tested `0 !== $id`, strictly, against integer
zero -- but `shortcode_atts()` returns what was typed, so a shortcode's `"0"`
took a branch a block's `0` did not. It was invisible while the resulting query
matched no rows, and diverged for real once combined: `[download id="0"
category="3"]` rendered nothing where the equivalent block rendered category 3.
The extracted renderer trims both to strings and treats `''` and `'0'` alike.

**`id` and `category` are strings on the block, not numbers.**
`[download id="1,2,3"]` is a documented feature, and a numeric attribute would
make the block say less than the shortcode it wraps.

**The icon sprite defeats naive identical-markup tests.** `icon()` emits the
whole SVG sprite with the *first* icon of a request and nothing afterwards, so
two renders in one PHP process are never byte-identical. `reset_sprite()` is
what the block tests call between renders; without it every "the two agree" test
fails on a difference that is not one.

## WP-CLI

`wp downloadmanager list|get|stats|reset-hits|delete`, registered as the bare
noun rather than the plugin slug. There is no REST namespace: the plugin
registers no `admin-ajax.php` action, so there is no client a route would be an
improvement for.

**Everything goes through `WP_DownloadManager_Download`, and that class exists
for a reason.** The listing query was inside the list table's `prepare_items()`,
beside the per-page preference and the paging it also has to work out; the
library totals were inside a method that echoed a table around them; the delete
was a protected method on the admin class. A second caller could only have
copied all three, and a copied delete is one more chance to forget that a local
file may be unlinked and a remote one never can be.

**`delete --delete-file` takes the file off the server**, which is the checkbox
the Delete File screen offers, and is why both destructive subcommands go
through `WP_CLI::confirm()` and a script has to pass `--yes`. It is a no-op for
a file stored as a remote URL: gluing a URL onto the end of the downloads
directory names nothing anybody meant to delete, and the screen does not offer
the checkbox for one either. Pinned from both sides in `test-cli.php`.

**`reset-hits` touches the counter and nothing else.** The Edit File screen
resets it as one column of a whole-row save and stamps `file_updated_date` on
the way through; that is a fact about saving that form rather than about the
counter, and a listing sorted by "last updated" should not reshuffle because
somebody cleared a tally.

**Nothing adds or edits a download.** Add File and Edit File offer four sources
and two of them are a browser handing over a multipart body, so a command can
only half implement the choice. A test asserts no `create` or `update`
subcommand exists, which makes growing one a decision rather than a gap somebody
fills.

**`list` and `stats` include the files marked Hidden**, because they report the
library's own inventory rather than what a visitor can see, and the Downloads
screen makes the same choice. The `file_permission != -2` rule in `CLAUDE.md` belongs to
the front-end queries.
