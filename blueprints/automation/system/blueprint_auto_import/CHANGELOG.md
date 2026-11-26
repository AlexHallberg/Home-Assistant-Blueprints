# Changelog

## v2026.11.0 - 2026-11-26

First release.

- Once a day, imports every automation and script blueprint in a GitHub repository that has no
  update entity with its name yet, using Spook's `blueprint.import`.
- Creates a persistent notification naming the imported blueprints. A run that imports nothing
  creates no notification and writes nothing to the log.
- Logs an error when GitHub does not return the file list, or when a file's blueprint name cannot
  be read.
- Every trigger, condition and action is named for readable traces.
