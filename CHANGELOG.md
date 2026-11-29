# Changelog

What changed for someone running this plugin. Versions before 0.15.0 are
recorded in the repository history.

This project is pre-1.0. A minor version may remove an option.

## 0.23.1

Released 2026-11-28.

### Changed

- The package description starts with the plugin's name, Drupal Patch Check.

### Fixed

- A patch on a `dev-1.x` or `1.x-dev` install of a project that has the branch
  `8.x-1.x` gets a verdict. It used to come back unknown. The fix is in the
  service, so every plugin version gets it.

## 0.23.0

Released 2026-10-18. Needs Composer 2.6 or newer.

### Changed

- The plugin needs Composer 2.6 or newer. It used to need 2.3. A site on an
  older Composer stays on the release that it has.
- A rewrite of the declarations writes one value per line, in the indentation
  of the file. The layout matches the output of `composer normalize`. It used
  to put nested values on as few lines as it could.
- When `add` patches a package for the first time, it inserts that package
  in alphabetical order: `drupal/webform` goes between `drupal/core` and
  `drupal/xmlsitemap`. It used to put the package last.
- `upgrade-patch-manager` writes non-ASCII characters in the patches file as
  they are. It used to escape them as `\u` sequences.

## 0.22.0

Released 2026-09-21. Needs patchcheck deployed on 2026-09-21 or later.

### Removed

- `--drop-tests` and `--keep-tests`, on `reroll`, `add` and
  `upgrade-patch-manager`. A run that passes either option gets a message that the option is gone.

### Added

- `--from-source`, on the same three commands. Pass it to keep every hunk of a
  re-roll. Use it when the site is installed from source, because a source
  install has the files that a release package leaves out.

### Changed

- A re-roll leaves out the hunks that touch a file that your release does not
  ship, and lists which ones. It read the archive of the release to decide, so
  the result follows what each project excludes.
- The rule applies to every project. It used to apply to core 12 and later.
- The set is no longer guessed from a path named `tests`. Core ships test
  traits under `tests/src/`, and removes a PHPStan baseline that contains no
  test, so the old guess was wrong in both directions.
- A plan reads `dropped_paths`, and falls back to `dropped_tests` for a
  service that was deployed before this release.

No released core tag contains the file that excludes the test paths of core,
so a core re-roll drops nothing today. A contrib project that excludes paths is
already affected.

## 0.21.0

- `drupatch:add <issue>` takes the URL of an issue, a work item or a merge
  request. The command ranks the requests against the installed release and
  copies the chosen diff, and requests a verdict. A failing patch is re-rolled,
  and the patch is declared and applied.
- `drupatch:upgrade-patch-manager` moves a 1.x site to 2.x in one run.
- On a 2.x site, `drupatch:check` fails a patch as `refused by 2.x` when only a lenient
  apply accepted it.
- Provenance moved from the `# drupatch` line into `extra.drupatch`.
- `--package drupal` selects `drupal/core`. Every core copy lands in
  `patch/core/`, named after the package.

## 0.20.0

- The warning about merge requests prints on every run, whatever the site
  configured. `--quiet` silences it.
- No opt-out key. JSON is unchanged, and still includes `summary.unpinned`.

## 0.19.0

- `--strict` is gone. It only ever added two failures, and the report shows
  both either way. A run that passes it gets a message.
- An unclear verdict no longer fails a run.
- The README was rewritten.

## 0.18.0

- With `extra.drupal-patch-check.private-paths` on, the request leaves out the
  paths of the patches of the site. Off by default.
- The request never contains a patch title or `extra.patches`.

## 0.17.1

- Printed lines only. The pointer to the merge request now prints under the file that it
  concerns. Seven other lines were shortened. JSON unchanged.

## 0.17.0

- An adopted URL patch lands under `patch/<project>/`, apart from a
  `patches` directory that the site manages by hand.
- `extra.drupal-patch-check.patch-directory` still overrides it. The files of a
  site on the old default stay where they are.

## 0.16.0

- The plugin does not write a re-roll that the service could not parse. The
  error message lists the failing file and its line, and the run still exits
  non-zero.
- A conflict file is never withheld when a person still has to edit it.

## 0.15.0

- A patch that applies and leaves a file that PHP cannot compile is now
  reported. `result.failure_mode` is `broken syntax`, and
  `result.syntax_errors` lists the failing files.
- The run exits non-zero, and `summary` gains a `broken` list of packages.
