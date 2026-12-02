# Changelog

Versions before v2026.10.0 are upstream releases; see the
[upstream commit log](https://github.com/edwardtfn/ha_auto_update_scheduled/commits/main).

## v2026.12.0 - 2026-12-02

Rebuilt on upstream v2026.12.0 (`0fe4dfb`), with the fork's own changes re-applied on top.
See [UPSTREAM.md](UPSTREAM.md) for what differs from upstream.

From upstream v2026.11.0 to v2026.12.0:

- Fixed: a failed or hanging update is no longer retried for the rest of the window, which
  kept Core and OS updates from ever running.
- Fixed: Home Assistant is only restarted inside the schedule, in out-of-schedule mode, or
  after this run installed something. A run started by a finished backup could restart
  Home Assistant at any time when a restart was pending.
- Fixed: the pre-update actions run before an actual restart, not only when the restart was
  skipped.
- Fixed: the post-update actions only run after something was installed, or when a run
  resumes after a restart, and no longer on every Home Assistant start or finished backup.
- Fixed: the "Update process started" helper is turned on when the updates start (after the
  backup) and off before the post-update actions, and stays on until a restart stops the run.
- Fixed: a run resumed after a restart is no longer blocked by the day-of-month range, and
  updates that time out but finish later count as installed.
- Fixed: excluded firmware updates, and the update modes and minimum patch versions for
  out-of-schedule entities, are respected. Out-of-schedule runs no longer install pending
  Core and OS updates outside the window.
- Added: restarts required by Marketplace integrations (Home Assistant 2026.11+) are
  detected.
- Added: a persistent notification when the backup mode needs a sensor that is not set.
- Added: "Minor and patches (skip major)" update mode.
- Added: optional additional schedule entities (schedules, toggles, binary sensors, switches)
  that also open the update window, for example to update on demand.

Fork changes:

- Fixed: with no schedule entity set, upstream v2026.11.1 and later never installed anything.
  An empty schedule again means updates are installed whenever they are found.
- Changed: conditions and actions no longer all have a name; traces show upstream's step names.
  This keeps the fork close enough to upstream to merge its releases.
- Changed: the fork's fix for the "Update process started" helper is replaced by upstream's,
  and the backup is no longer skipped by a helper turned on earlier in the same run.
- Changed: the README is upstream's, with a section on this fork.
- Kept: per-type minimum patch versions, the install and error log, the 6-hour limit on
  resuming, and quiet overlapping runs. Existing automations need no changes.

## v2026.10.3 - 2026-10-16

- Changed: the description and file header no longer send support requests and bug reports to the
  original author. Problems with this fork go to this repository's issues, as is, without support.

## v2026.10.2 - 2026-10-16

- Changed: the minimum patch version is set separately for core/OS, firmware and general
  updates (`core_os_minimum_patch_version`, `firmware_minimum_patch_version`,
  `general_minimum_patch_version`), so one automation can hold back core updates while
  installing add-on and HACS updates straight away.
  **Breaking:** the old `minimum_patch_version` input is removed. Automations that set it
  need the new input(s) instead; otherwise the filter is off.
- Fixed: an "Update process started" toggle left on by a run that did not finish made every
  later run count as resuming and skip its backup. A run now only resumes when it was started by
  a restart or reload and the toggle turned on within the last 6 hours. A left-over toggle is
  reset, the run makes its backup as normal, and the install log notes it.
- Changed: runs triggered while another run is going are dropped silently instead of logging an
  "Already running" warning each time.
- Changed: the README is rewritten for this fork.

## v2026.10.1 - 2026-10-16

- Changed: renamed to "Home Assistant Auto-update".
- Fixed: with no schedule entity set, the install log said "(the schedule ended)" on every
  "not installed" entry.
- Changed: the schedule entity input says it can be left empty to install updates whenever they
  are found, and the "Schedule is on" trace steps now read "(or no schedule is set)".
- Changed: the version is no longer part of the blueprint name; it is in the description.
  Spook's update entity takes its entity ID from the name, so a version there would stay frozen
  in the entity ID after updates.

## v2026.10.0 - 2026-10-16

First release of this fork, based on upstream v2026.6.0 (`1924a7f`).

- Added: every condition and action has a name, so traces show why a run stopped.
- Added: optional install log and error log files (File integration notify entities).
- Fixed: the "Update process started" toggle was handled as a list, so resuming after a
  restart was never detected and, with the toggle set, the backup was always skipped.
- Changed: `source_url` and the import badge point at this repository.
