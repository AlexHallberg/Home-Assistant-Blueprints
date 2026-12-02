# Upstream

This blueprint is a fork of
[edwardtfn/ha_auto_update_scheduled](https://github.com/edwardtfn/ha_auto_update_scheduled)
by [Edward Firmo](https://github.com/edwardtfn).

## License

Upstream does not publish a license. The MIT license at the root of this repository
does **not** apply to this folder; the original work remains Edward Firmo's.

## Sync state

| Field            | Value                                                          |
| ---------------- | -------------------------------------------------------------- |
| Imported with    | `git subtree add` (full history)                               |
| Upstream commit  | `0fe4dfb` (Merge pull request #37 from edwardtfn/release/v2026.12.0) |
| Upstream version | v2026.12.0                                                     |
| Fork version     | v2026.12.0 (see [CHANGELOG.md](CHANGELOG.md))                  |

## Changes in this fork

The fork aims to stay as close to upstream as it can. With v2026.12.0 it was rebuilt on
upstream's file, and only the changes below were re-applied. Code added by the fork is
marked with a `Fork:` comment.

- `source_url`, the README import badge and the problem-report links point at this
  repository. The file header and the blueprint description carry a fork notice, and the
  blueprint is named "Home Assistant Auto-update", with the version in a `Version` line of
  the description instead of the name.
- An empty schedule installs updates whenever they are found. Upstream's shared
  `schedule_window_open` condition never passes when no schedule entity is set; the fork adds
  an `is_schedule_unset` branch.
- `minimum_patch_version` is split into `core_os_minimum_patch_version`,
  `firmware_minimum_patch_version` and `general_minimum_patch_version`, in the place of
  upstream's single input.
- Resume detection: only a run started by a restart or reload, with the "Update process
  started" helper turned on within the last 6 hours, resumes. Any other run that finds the
  helper on turns it off first and runs as new, with a backup.
- Optional install log and error log (File integration notify entities), in the
  `install_log_section` inputs. The writes sit next to upstream's logbook calls.
- `max_exceeded: silent` instead of `warning`.
- The README is upstream's, with a "This fork" section added at the top.
- Upstream's `.github` and `.rules` folders were moved to the repository root, and upstream's
  workflow that syncs a legacy copy to its own repository is not used.

Earlier fork releases also named every condition and action with an `alias` and fixed the
"Update process started" helper being read as a list. The aliases were dropped in v2026.12.0 to
stay close to upstream, and upstream fixed the helper in v2026.11.2.

## Pulling upstream changes

From the repository root:

```bash
git remote add upstream-auto-update https://github.com/edwardtfn/ha_auto_update_scheduled.git
git fetch upstream-auto-update
git subtree merge --prefix=blueprints/automation/system/auto_update_scheduled upstream-auto-update/main
```

Expect conflicts only where the fork changed upstream's lines:

- the file header, the blueprint `name`, the version heading in the description and
  `source_url`: keep this repository's, and move the version to the fork's `Version` line;
- the `minimum_patch_version` input and its three uses: port the change to all three
  per-type inputs;
- `is_resume_after_restart` and `max_exceeded`;
- the README badge URL.

Upstream changes to `.github` or `.rules` arrive as modify/delete conflicts, since those
folders were moved out; resolve them by deleting the files again and porting anything
useful to the root copies.

After a merge, check that new upstream steps near the logbook calls get an install log write
where the fork logs that kind of event, and update the sync table above.
