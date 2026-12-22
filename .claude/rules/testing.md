---
paths:
  - "tests/**"
  - "bin/test*.sh"
  - "phpstan*"
  - "uninstall.php"
  - "includes/class-wp-downloadmanager-install.php"
  - "includes/class-wp-downloadmanager-options.php"
---

# Migrations and tests

## Migrations, and why they are tested through a browser

`maybe_upgrade()` hangs off `init` (priority 5) as well as activation, because
activation hooks do not fire on a plugin update — the usual reason a migration
never runs at all. It costs a current site nothing: `is_behind()` reads one
autoloaded row and compares two strings, so there is no query and the lock below
is never reached. What it does change is that the migration can now run on a
front-end request rather than only an admin one, which is why **the upgrade
takes a lock before it does anything** — two visitors arriving together would
otherwise both migrate, and both add their own 1 to every `file_category`. The
lock is an `add_option()` row, because the unique key on `option_name` is the
only atomic thing available on a site with no persistent object cache;
`wp_cache_add()` succeeds in every request on such a site and would protect
nothing. An abandoned lock times out rather than stranding the site.

`tests/e2e/upgrade.spec.js` drives that path, and three things about it are
worth knowing before changing either side:

* **The legacy row wins over an existing current row.** The migration seeds from
  `all()` and lays the old rows over it, because the old rows are what the site
  was actually running on. The opposite reading is equally plausible from the
  code, so the test asserts both halves: a dedicated `download_*` row wins, and
  a setting no legacy row names survives untouched.
* **Read the row raw when the question is "was it written".** `all()` merges
  over the defaults, so it cannot tell a written row from an absent one — which
  is the state a migration that read, deleted and never wrote leaves behind.
  Seed the *shipped* defaults for the same reason.
* **The migration runs on `init` (priority 5) and `register_setting()` on
  `admin_init`**, so the migration runs before `register_setting()` touches the
  row. That order used to be load-bearing twice
  over, and neither dependency was asserted anywhere. `save()` now adds the row
  outright when a bare `get_option()` says it is absent, so an install whose
  migrated settings equal the defaults no longer writes nothing while its old
  rows are deleted anyway; and `sanitize_categories()` now accepts the stored
  array as well as the textarea's string, so the sanitize pass core runs on every
  `add_option()`/`update_option()` no longer collapses the category list to one
  blank entry. Both are pinned by tests that write through the door with
  `register_setting()` already in place.

## Tests

`test-admin-writes.php` and `test-security.php` are the ones to read first —
between them they cover the Add/Edit write paths and the permission gate.
`test-wpstats.php` pins the shared-row hazard in `CLAUDE.md` (commit `e498907`).

`bin/test.sh` runs PHPUnit, `bin/test-multisite.sh` the network pass, and
`bin/test-e2e.sh` the Playwright suite. **Run them rather than trusting a note
about their last result** — CI is the authority, and this file cannot be.

**Static analysis.** `composer analyse` runs PHPStan at level 8 over the main
file, `uninstall.php` and `includes/`, and CI fails on anything it reports.
`phpstan-baseline.neon` holds the errors that already existed when the analysis
was switched on — a new one fails the build, and a fixed one leaves a stale
entry that PHPStan names and that gets deleted rather than regenerated around.
Regenerating the whole baseline to make a run green is the one thing the file
exists to prevent. `phpstan-stubs/constants.stub` declares only the constants
the main file computes with a function call, which PHPStan will not call to
find out; never a literal it already defines, because that is a second copy of
the version string.

Two things the e2e suite has already been caught on. It once asserted the active
tab read "General" — renaming a tab is never only the label. And a scalar legacy
row reads back from `wp_options` as a **string**: `update_option(
'download_method', 2 )` comes back as `"2"`, while the rows that were arrays
keep their types. Every reader casts, so it has never mattered in the plugin;
a test asserting the integer is asserting something untrue of every install.
