# Auto-import blueprints from GitHub

Once a day, imports every automation and script blueprint in a GitHub repository that is not in
Home Assistant yet. New blueprints in this repository then appear on every instance without
clicking an import button. Updates to blueprints already imported stay with
[Spook's update entities](https://spook.boo/blueprint/).

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.][import-badge]][import]

[import-badge]: https://my.home-assistant.io/badges/blueprint_import.svg
[import]: https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FAlexHallberg%2FHome-Assistant-Blueprints%2Fmain%2Fblueprints%2Fautomation%2Fsystem%2Fblueprint_auto_import%2Fblueprint_auto_import.yaml

## Requirements

- [Spook](https://spook.boo/), which provides the `blueprint.import` action and the update entity
  for each imported blueprint.
- The two `rest_command` entries below.

## Setup

Once per Home Assistant instance:

1. Add this to `configuration.yaml`, or to a file in your packages folder:

   ```yaml
   rest_command:
     # The repository's file list, from the GitHub API.
     blueprint_auto_import_tree:
       url: "https://api.github.com/repos/{{ repository }}/git/trees/{{ branch }}?recursive=1"
       method: GET
       headers:
         Accept: application/vnd.github+json
       timeout: 30
     # The text of one file, by its raw.githubusercontent.com URL.
     blueprint_auto_import_file:
       url: "{{ url }}"
       method: GET
       timeout: 30
   ```

2. Restart Home Assistant, or reload REST commands under **Developer tools** > **YAML**.
3. Import this blueprint with the button above. This is the last import button you need to click
   for this repository.
4. Create an automation from it. The defaults import from this repository's `main` branch at 05:00.

## Inputs

| Input | What it does |
| ----- | ------------ |
| GitHub repository | The repository to import from, as `owner/name`. Default `AlexHallberg/Home-Assistant-Blueprints`. |
| Branch | The branch to read the blueprints from. Default `main`. |
| Time | When to look for new blueprints every day. Default 05:00. |

## How it works

1. Gets the repository's file list from the GitHub API and keeps the `.yaml` files under
   `blueprints/automation/` and `blueprints/script/`. Template blueprints are left out.
2. Fetches each file and reads its blueprint `name:`.
3. Skips the blueprint when an update entity has that name as its title. Spook gives every imported
   blueprint such an entity, within about five minutes of the import.
4. Imports the rest with `blueprint.import`. The file lands at
   `blueprints/<domain>/<owner>/<file>.yaml`, the same place the import button puts it.
5. Creates a persistent notification listing the blueprints it imported.

A run that finds nothing new creates no notification and writes nothing to the log.

## Why it skips instead of importing everything

Spook's `blueprint.import` refuses to overwrite a file that already exists and fails with an error.
Home Assistant logs that error even when the action is set to continue on error, so importing
everything every day would log one error per blueprint already here.

## When something goes wrong

These are logged as errors (logger `blueprint_auto_import`), so they show under **Settings** >
**System** > **Logs**:

- GitHub does not return the file list, for example a wrong repository or branch, or GitHub's limit
  of 60 unauthenticated API requests per hour per IP address. The run stops.
- A file cannot be fetched, or its blueprint `name:` cannot be read. That file is skipped; the
  others are still imported.
- `blueprint.import` fails. Home Assistant logs the error and the run stops. The notification still
  lists what was imported before it.

## Limitations

- Blueprints are matched by name, because Spook's update entity does not show the source URL. A
  blueprint renamed in the repository looks new until Spook's update with the new name is installed;
  until then the daily import fails with "file exists".
- The name is read with a pattern rather than a YAML parser: the first line indented by exactly two
  spaces that starts with `name:`. Plain, single-quoted and double-quoted names work. A name with
  escape characters, a trailing comment or a multi-line value will not match Spook's title, so the
  blueprint looks new every day and the import fails with "file exists".
- Only blueprints added to the repository are imported. Updates stay manual, through Spook.
