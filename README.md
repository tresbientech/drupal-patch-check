# Drupal Patch Check

A composer plugin for sites with Drupal patches. It reports which of your
patches still apply after an update, and which ones a release already fixed.
It also re-rolls the patches that broke.

```
$ composer drupatch:check --target latest

Drupal Patch Check: 4 patches for a move from core 10.2.4 to 11.4.6 (the newest drupal/core-recommended allows)

  acme/private_module 8.2.5   6 patches skipped (not a drupal.org project)

  drupal/addtoany 2.0.5 → 2.0.7   1 applies
     #1 · applies   Add SRI to script                               add_SRI_to_JS_file.patch
                    context drifted, your patch manager still applies it

  drupal/yoast_seo 2.0.0-alpha10 → 2.2.0   1 conflicts, 1 merged
     #1 ✓ merged    Uncaught DOMException: Failed to execute 'rem…  3394487-failed-to-execute-remov…
     #2 ! conflicts Metatags depending on URL cause errors for un…  yoast_seo-3110455-22.patch
                    src/EntityAnalyser.php:211: patch failed

  drupal/diff 1.1.0 → 1.10.0   1 conflicts
     #1 ! conflicts Display current revision                        3359192-display-current-revisio…
                    src/Form/RevisionOverviewForm.php:4: patch failed
                    src/Form/RevisionOverviewForm.php:95: patch failed

  patches: 1 applies, 2 conflicts, 1 merged

  Next:  composer drupatch:reroll --target 11.4.6   writes the 2 re-rolls and drops the shipped entry from composer.json
```

## Remote service call

The plugin cannot judge a patch on its own. It posts your patches to
[`api.tresbien.tech/v1/composer/scan`](https://api.tresbien.tech/v1/composer/scan),
which has a mirror of every drupal.org release and does the work.
[Très Bien Tech](https://tresbien.tech), a Drupal contributor for a long time,
runs the service.

Installing the plugin sends nothing. Four commands call the service: the check,
the re-roll, the add and the upgrade. With the `hook` setting on, every
`composer update`, `require` and `remove` calls it too. The pin does not
call it.

Set `DRUPATCH_ENDPOINT` in the environment to send the call to another
address. Nothing in composer.json can change it.

See [Settings](#settings) for the contents of the request and for what you can
leave out.

## Install

```
composer require --dev tresbientech/drupal-patch-check

# composer loads the plugin's commands and its hook only once it is allowed
composer config allow-plugins.tresbientech/drupal-patch-check true
```

An interactive install prints this once per site:

```
Drupal Patch Check is installed. It sends your patch data to api.tresbien.tech.
Review what is sent by running composer drupatch:check --dry-run.
This site runs cweagans/composer-patches 1.x. 2.x is the line to be on.
It applies with git apply alone and locks a hash per patch.
See what moving costs: composer drupatch:upgrade-patch-manager --dry-run
```

The first two lines print when composer.json has no `hook` setting. The last
three print on a site that runs cweagans/composer-patches 1.x. You cannot turn
them off with a setting.

## The commands

```
composer drupatch:check                   judges every patch, writes nothing
composer drupatch:pin                     copies every patch declared as a URL into your site
composer drupatch:reroll                  writes what merges, and rewrites your declarations
composer drupatch:add <issue>             copies a merge request in, checks it and declares it
composer drupatch:upgrade-patch-manager   moves your site to cweagans/composer-patches 2.x
```

`composer drupal-patch-check` runs the check too.

They read the same declarations as cweagans/composer-patches:
`extra.patches` in composer.json, and the patches file that is set in your
settings.
Both the title-to-file map and the expanded object form are read.

| Option | Commands | Effect |
| --- | --- | --- |
| `--package <name>` | check, pin, reroll | Acts on one package. Repeatable. |
| `--patch <source>` | check, pin, reroll | Acts on one patch, as the path or URL you declared. Repeatable. |
| `--target <core>` | check, reroll | Judges against this core. `latest` is the newest core that your constraint allows. |
| `--format table\|json` | check, pin, reroll | `table` by default. |
| `--dry-run` | all five | The check and the re-roll print the request and stop. The others write nothing. |
| `--force` | pin, reroll, add, upgrade | Skips the git check, and replaces a patch file that git reports as changed or untracked. |
| `--from-source` | reroll, add, upgrade | Keeps every hunk, including the files that a release package leaves out. |
| `--decisions <file>` | reroll | Sends the decisions for the regions from a JSON document. `-` reads stdin. |
| `--mr <number>` | reroll, add | Uses this merge request of the issue without a prompt. |
| `--refresh` | pin | Fetches the new commits of a merge request that was copied earlier. |
| `--vendor` | upgrade | Copies every patch into the site. Without it, only the patches that a re-roll lands on. |

A re-roll leaves out the files that a release package does not ship. It reads
the archive of the release tag to find them. With `--from-source`, every hunk stays. That option is for a site installed from source, because that site has every file. The run prints a count, as in `the re-roll left out 2 files your release does not ship, so your patch
holds the fix alone`.

The re-roll, the pin and the add check git for the state of composer.json and
the patches file before they call the service or write anything. The run stops and prints the
file when:

- the patches declared there differ from the last commit
- the site is not in git

`--force` skips the git check, and `--dry-run` never runs it.

## Moving to cweagans/composer-patches 2.x

Under 2.x, every patch applies with `git apply` alone. A patch that applied
under 1.x only with fuzz stops applying. One command moves the site:

```
$ composer drupatch:upgrade-patch-manager
```

It re-rolls each patch that fails under 2.x and moves your declarations into
a patches file. It also moves your settings and requires `^2`. Then it runs
`composer update cweagans/composer-patches --with-dependencies`,
`composer patches-relock` and `composer patches-repatch`. The site ends on 2.x
with its patches applied.

The patches file is the file set in 1.x `extra.patches-file`, or
`patches.json` when that is unset. The settings change this way:

- `extra.patches-ignore` becomes `extra.composer-patches.ignore-dependency-patches`
- `extra.patches-file` becomes `extra.composer-patches.patches-file`
- `extra.patchLevel`, `extra.enable-patching` and
  `extra.composer-exit-on-patch-failure` are dropped, because 2.x reads none of
  them
- the plugin records a depth for a patch only when it applies at a depth other than its
  package default: 2 for `drupal/core`, 1 for the rest

`--dry-run` prints what the run would change and the commands that it would run. A
command that fails stops the run, and the report lists the commands left.
Run the upgrade again to run them.

The upgrade writes neither composer.json nor the patches file, and the site
stays on 1.x, when:

- a re-roll has regions left to decide
- a patch that fails under 2.x has no clean re-roll
- a copy or a re-roll could not be written

The report lists those patches. For open regions, decide them, run
`composer drupatch:reroll`, then run the upgrade again.

The upgrade writes nothing when git reports that composer.json or the patches
file changed, or when the site is not in git. Commit them first, or pass `--force`.

## Adding a patch from an issue

`composer drupatch:add <issue>` takes the URL of a drupal.org issue, the URL
of its work item on GitLab, or the URL of a merge request. It needs
cweagans/composer-patches 2.x. On a 1.x site it points to
`drupatch:upgrade-patch-manager`.

The run:

- takes the issue's only merge request, or lists them and prompts for one
- copies the diff into the site and requests a verdict from the service
- re-rolls a patch that fails, over the copy
- removes the copy and declares nothing when the release already contains the fix
- declares nothing when a re-roll has regions left to decide, and prints them
- otherwise declares the patch, then runs `composer patches-relock` and
  `composer patches-repatch`

## Patches declared as a URL

A patch declared as `https://git.drupalcode.org/project/webform/-/merge_requests/940.patch`
is downloaded on every install. On a site that runs cweagans/composer-patches
1.x, these runs warn about it:

- `composer install`, `update`, `require` and `remove`
- `composer drupatch:check`, `drupatch:reroll` and `drupatch:pin`

```
  1 patch is declared as a merge request URL. Anyone with a drupal.org
  account can push to a merge request, so what composer applies here can
  change between two installs. Run: composer drupatch:pin
```

A check run also prints `declared as a merge request URL` under each such row.
You cannot turn the warning off with a setting, and it makes no network call.
The add and the upgrade do not print it. 2.x records a hash per patch and
rejects bytes that changed, so the warning never appears on a 2.x site.

`composer drupatch:pin` copies the patch into your repository and points the
declaration at the file:

```
$ composer drupatch:pin
Drupal Patch Check: 1 patch copied into the site

  copied into the site:
    drupal/webform: 3521733: browser back/forward cache
      patch/webform/mr940.diff

  composer.json: 1 declaration now points at a file in the site
```

The copy is written under `patch/`, or in the directory that `patch-directory`
sets. The folder has the name of the package: `webform` for `drupal/webform`,
`core` for `drupal/core`.

The file contains the diff and nothing else. The declaration records where the
bytes came from, under `extra.drupatch`, which cweagans/composer-patches 2.x
copies into `patches.lock.json` untouched:

```json
"drupal/webform": [
    {
        "description": "3521733: browser back/forward cache",
        "url": "patch/webform/mr940.diff",
        "extra": {
            "drupatch": {
                "mr": "https://git.drupalcode.org/project/webform/-/merge_requests/940",
                "base": "e0f2f213bd2103d4d020d4800aed82643ec40b5f",
                "head": "ec708af86e4565bc55739e65dd203e26caaf4553",
                "fetched": "2026-09-10"
            }
        }
    }
]
```

Once the declaration points at a file, that record is the only link back to the
merge request. `pin --refresh` reads it, looks for new commits on the request,
and fetches them. A bare `pin` run does not look for new commits on the request when a copy is already in place. Nothing else fetches new bytes.

The record has no hash. 2.x hashes every patch that it locks, a local file
included, and rejects a patch if its bytes changed.

Pin does not overwrite a copied patch that git reports as changed. `--force`
does.

A commit URL is copied the same way, as
`commit-<first 12 characters of the sha>.diff`. Any other URL is copied under
the name at the end of the URL.

## Re-rolls

A re-roll that merges cleanly replaces the patch file. One that leaves markers
is written as `.conflict.patch` beside it. Your declarations never reference
it, so a half-merged patch never gets installed. The declaration of a
patch that the release already contains is dropped.

Inside the conflict file, each open region sits between a
`# drupatch region N file` line and a `# drupatch end N file` line. Replace
the text between them, or leave it empty to drop the region, then run
`composer drupatch:reroll` again. The report lists every region as its file and
index.

Use `--decisions` to decide regions without editing the file. Each entry has
the patch as you declared it, the file and the region index. It also has
either `choice`, with the value `release` or `patch`, or `text`, with the text
to put there:

```json
{
  "decisions": [
    {"source": "patches/webform/fix.patch", "file": "src/Entity/Webform.php", "region": 0, "choice": "release"},
    {"source": "patches/webform/fix.patch", "file": "src/Entity/Webform.php", "region": 1, "text": "return $build;\n"}
  ]
}
```

If the document and a conflict file both cover the same region, the document
takes precedence.

A patch declared as a URL has no file to replace. The re-roll rejects it and
points to `composer drupatch:pin`.

On a 2.x site, a conflicting local patch can belong to a drupal.org issue. Its
title starts with the issue number, or its file name contains it. The re-roll
then uses one of the merge requests of that issue, copies it in and merges from
it. Pass `--mr <number>` to pick the request for a run that cannot prompt.

## Verdicts

| Verdict | Meaning |
| --- | --- |
| `applies` | The patch applies to the release and its fix is not upstream. Keep it. |
| `merged` | The fix is already in the release. Drop the entry. |
| `conflicts` | The patch does not apply and its fix is not upstream. |
| `unknown` | The patch was sent and came back without a verdict, and the row shows the reason. |
| `skipped` | The patch was never sent, so it has no verdict. `drupatch:check` lists these. A re-roll run lists them only when it judged nothing. |

A patch can apply and still leave a file that the site cannot load. The
service reads PHP, YAML, JSON, JavaScript and Twig files for this. The verdict
stays `applies`, and a line under the row starts with `broken syntax`,
followed by the file and line. The check headline counts every patch. The package tally, the `patches:` tally and the
hook headline count broken syntax separately.

On a 2.x site, a patch that only a lenient apply accepts is `refused by 2.x`.
The check, the re-roll and the add interpret it this way, and the hook prints the
verdict as the service sent it. The verdict stays `applies`, and both tallies
count it separately:

```
  drupal/webform 6.2.9   1 refused by 2.x
     #1 ! applies   Fix the alter hook                                                   alter.patch
                    your patch manager refuses it; `composer drupatch:reroll` writes a version it applies

  patches: 1 refused by 2.x
```

## Exit codes

- `0`: every patch in scope applies, is already in the release, or came back
  `unknown`
- `1`: a patch conflicts, has broken syntax, is refused by 2.x, or came back
  with a verdict that the installed plugin does not recognize
- `2`: the check, the re-roll or the pin failed: no answer from the service, an
  unreadable site, or a failed write

The re-roll takes its exit code from the verdicts, so a run that wrote a clean
re-roll still exits 1. The pin exits 1 when it could not copy a patch. The add
and the upgrade exit 1 when they stop.

## JSON output

`--format=json` prints one JSON document on stdout, and every note on stderr.
Its top-level keys:

- check and re-roll: the service's answer as received, then `summary`,
  `written` and `refused`
- pin: `vendored`, `kept`, `moved`, `refused` and `rewritten`

## Settings

Every setting goes under `extra.drupal-patch-check` in your composer.json.

```json
{
  "extra": {
    "drupal-patch-check": {
      "hook": true,
      "patch-directory": "patches"
    }
  }
}
```

| Key | Default | Effect |
| --- | --- | --- |
| `hook` | `false` | Print the patch verdicts after every `composer update`, `require` and `remove`. Each of those runs then calls the service. |
| `patch-directory` | `patch` | Where a copied patch is written. |

`hook` covers the verdicts alone. The warning about merge requests prints
either way.

### What the request holds

The request is about your drupal.org packages: the ones that composer installed from
packages.drupal.org, plus core.

Sent:

- four keys from `composer.json`: `require`, `require-dev`,
  `minimum-stability` and `prefer-stable`
- one trimmed `composer.lock` entry per package
- one entry per patch that you declare in `extra.patches` or in the patches file
- `client`: the plugin name and plugin version
- `target_core`: the target core of the run, empty without `--target`
- `reroll`: whether the run requests re-rolls
- `candidates`: with `--target`, the release that composer would install for each
  patched package
- `installed_core`: the core requirement that each installed release declares, read
  from your vendor directory
- `drop_tests`: what a re-roll does with a file that the release package leaves
  out, sent only with `--from-source`, an option under which every hunk is kept

For each declaration, the request has:

- `package` and `patch`: the package and the patch text
- `merge_patch`: the `.diff` form of a merge request declared as `.patch`
- `upstream`: the URL of the merge request, for a patch declared as one
- `provenance`: for a copied patch, the origin of its bytes, as `mr`,
  `commit` and `base`, plus `url` when that URL is on drupal.org or
  git.drupalcode.org
- `resolutions`: the regions that you decided in a conflict file or a `--decisions`
  document

Not sent:

- every other package you have, so a private module or a path repository is
  never mentioned
- your `repositories`, `config`, `autoload` and `scripts`
- the titles that you gave your patches
- the paths where you keep your patches, and every patch URL that you declared,
  unless it is the URL of a merge request
- a copied patch's head commit, fetch date and re-roll release
- a copied patch's URL on any host other than drupal.org and git.drupalcode.org

A path can reveal information. `patch/acme_dam/CUP-1341_preview.patch` shows a
reader your client and your ticket number, so the request never contains it. A
URL on another host can reveal as much, so the request leaves it out too. The
URL of a merge request is sent, declared or copied, and so is the URL of a
drupal.org attachment that you pinned. Both are public pages. The service reads
a merge request to report whether a release already contains the fix.

The request always contains the patch text as written, because the service
judges it. If a patch repeats the ticket number in a comment, the comment is
sent too.

`composer drupatch:check --dry-run` prints the request.

## Requirements

PHP 8.1 or newer and Composer 2.6 or newer. It adds no runtime dependency
beyond `ext-json`, because it runs inside your own composer process.

## License

MIT.
