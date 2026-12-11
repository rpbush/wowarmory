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

## Offloading work to a local-model CLI agent (maintainer's workstation only)

On the maintainer's main workstation, `opencode` is set up with two
self-hosted models (a Qwen4 model on a home server and a smaller local Qwen
model), so a session there can hand small jobs to a separate CLI agent instead
of spending its own context and vendor usage on them. Both models are
self-hosted, so work given to them stays on the maintainer's own
infrastructure. This applies on that workstation only; anywhere else, check
what is installed first.

- **What to offload:** light admin work, simple coding tasks, online lookups
  and other small, self-contained jobs. Give the agent one clear task and the
  paths it needs. You stay responsible for the result: read it and check it
  before you rely on it. Commits and pushes stay with you.
- **How to start one:** `o4 "<task>"` runs one job on the server model,
  `o9 "<task>"` runs one job on the local model, and `oc` is the same wrapper
  for anything else. Always go through these wrappers: they supply the
  credentials. The agent works in the directory it is started in. Put
  `OPENCODE_ENABLE_EXA=1` in front of the command when the task needs web
  search; the search queries are the one part that goes to an external
  service, so keep private data out of a task that has it turned on.
- **Exit watcher, required.** Whoever starts a CLI agent (opencode or any
  other) must hold a watcher that notifies that same session, inside its own
  terminal interface, when the agent exits. Use your harness's own mechanism:
  in Claude Code, start the agent with Bash `run_in_background` (the session
  is notified when it exits) or watch it with Monitor; in other CLIs, their
  equivalent tracked background task. If yours has none, run the agent in the
  foreground within the tool's time limit, so that the call returning is the
  notice. A log file, a marker file, mail or any other place nobody is
  watching is not a watcher, and neither is a detached process (`nohup`, `&`,
  `setsid`, a detached tmux) that reports nothing back to your session. The
  agent's output may go to a file; the exit notice may not. If the agent has
  exited and no notification appeared in your session, the wrong watcher is
  configured: fix it before you start another agent. Start agents
  non-interactively (`o4`, `o9`, `oc run`), not in the interactive `oc`
  screen.
