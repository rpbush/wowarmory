# AGENTS.md

## What this is
A copy of **Shadez/wowarmory**, an archived World of Warcraft Armory web app for
MaNGOS and TrinityCore servers (PHP 5, MySQL 5, Apache with mod_rewrite). Upstream
closed support (see `README`); its last release was 5.02 in May 2011. The last upstream commit is from 2012-03-25, and this
repository has no local commits on top of it yet. See `README` and `INSTALL`.

## Rules for changes
- Treat the tree as upstream code. Do not restructure, reformat, rename or
  "modernise" upstream files. Keep any local change small, focused and easy to
  diff against upstream.
- Do not remove or alter Blizzard copyright notices in files or page footers
  (the README requires this). Keep the GPL `LICENSE` intact.
- No secrets in commits. `includes/classes/configuration.php` (copied from
  `configuration.php.default`) holds DB usernames and passwords, and the repo has
  no root `.gitignore` excluding it. Never commit it. Only edit the `.default` template.
- Workflow: GitHub flow. Work on a branch and open a PR against `master`.
  Do not push to `master` directly.

## Layout pointers
- Root `*.php`: one entry script per Armory page. `includes/armory_loader.php`
  bootstraps; the core classes are in `includes/classes/class.*.php`.
- `_layout/`, `_content/<locale>/`, `_css/`, `_js/`, `images/`: templates,
  locale strings and static assets. `admin/`: admin panel (disabled upstream in r504).
- `sql/`: base DB dumps (`.7z`) plus `sql/updates/` incremental updates.
- `tools/mangos/`, `tools/trinity_core/`: core patches and character-DB SQL.
- `includes/revision_nr.php` sets `ARMORY_REVISION` / `DB_VERSION`. Upstream
  commits carried an `[NNN]` revision prefix in their subjects.

## Verify
There is no build system, test suite or CI. At most, run `php -l <file>` on
changed PHP files (the code targets PHP 5, so newer PHP may warn on legacy syntax).
