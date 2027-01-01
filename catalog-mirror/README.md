# Mirror project for a self-hosted CI/CD Catalog

🌍 **Languages:** ![USA Flag](https://flagcdn.com/w20/us.png) **English (this file)** · [![Brazil Flag](https://flagcdn.com/w20/br.png) Português](README.pt-BR.md)

GitLab only lists components that live in a project on the GitLab instance
itself, so a GitHub repository cannot be published to the catalog directly.
This directory holds the pipeline for a small mirror project that closes that
gap: it watches releases of
[`Tooark/template-security-scanner`](https://github.com/Tooark/template-security-scanner),
copies `templates/` across for every release it has not published yet, and
publishes each one to the internal catalog. The README and `examples/` go with
them, [rewritten](#what-the-catalog-page-shows) so that the page of the catalog
shows the include of the mirror and not the one of GitHub.

GitHub stays the source of truth. Nothing is authored here.

## What the pipeline does

Two kinds of pipeline run in the mirror, one job each:

| Pipeline              | Started by                                             | Job       | What it does                                                                                                             |
| --------------------- | ------------------------------------------------------ | --------- | ------------------------------------------------------------------------------------------------------------------------ |
| On the default branch | the weekly schedule, **Run pipeline**, or a push to it | `sync`    | Lists the upstream releases and, oldest first, commits the files of each one that has no tag here yet and pushes its tag |
| On a version tag      | `sync`, which pushes one tag per release               | `release` | Publishes that tag to the CI/CD Catalog                                                                                  |

Nothing else starts a pipeline: `workflow:rules` leaves out every other
branch and every tag that is not a bare `MAJOR.MINOR.PATCH`. That is on
purpose. `sync` pushes its commits to the default branch, so it must never run
from the head of another one, and only the tags it creates are published.

**The weekly check is the schedule, and the schedule is yours to create.**
GitLab keeps pipeline schedules in the project, not in the repository, so
`.gitlab-ci.yml` cannot bring one. [Step 6](#one-time-setup) of the setup
creates it. Until then the mirror looks for a new release only when someone
runs the pipeline by hand, and `sync` says so in its log whenever it was not
started by a schedule.

Re-running `sync` when nothing changed is a no-op, so the schedule can be as
aggressive as you like. Two runs never overlap: `sync` holds a
`resource_group`, so a manual run that meets the scheduled one waits for it
and then finds nothing left to publish.

`sync` publishes every release it is missing, not only the newest one. A patch
released in the same week as the next version still reaches the catalog, and
so does a fix released later for an older line — otherwise `@1.3` would stop
at whichever patch the schedule happened to catch. The default branch follows
the newest release; an older line is published by its tag alone. A new mirror
therefore publishes the whole release history on its first sync, one release
pipeline per version.

The `release` job runs `glab`, which the `release` keyword uses on GitLab 18.0
and later. On an older instance, switch its image to
`registry.gitlab.com/gitlab-org/release-cli`.

## What the catalog page shows

The catalog shows the `README.md` of the mirror, and that file is written for
GitHub: its includes are remote, and its links go to `github.com`. Someone who
found the component in your catalog should be able to copy what the page
shows. So `sync` copies `README.md` and `examples/` with `templates/`, and
rewrites both before it commits a release:

| In the release on GitHub                                                                                       | In the mirror                                                             |
| -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `remote: "https://raw.githubusercontent.com/Tooark/template-security-scanner/v<version>/templates/<name>.yml"` | `component: $CI_SERVER_FQDN/<path of the mirror>/<name>@<version>`        |
| `component: $CI_SERVER_FQDN/tooark/ci-security-scanner/<name>@<version>`                                       | `component: $CI_SERVER_FQDN/<path of the mirror>/<name>@<version>`        |
| A link to `github.com/Tooark/template-security-scanner/blob/main/examples/...`                                 | A link to `examples/...` in the mirror, at the tag of that version        |
| The lines between a `github-only:start` and a `github-only:end` comment                                        | Nothing: upstream marks with them what is only true of the remote include |

The path is `$CI_PROJECT_PATH` of the mirror, so the page is right wherever the
project lives, and the `inputs:` of an include are left as they are: a
component takes the same ones. Only includes of a template the release carries
are touched. Everything else in the README still points at GitHub, which is
where the changelog, the Portuguese README and the issues are.

One remote include is left on purpose, the one pinned to a commit hash under
_Security notes_: only a remote include can do that.

Upstream tests the rewrite on every change to its README and its examples, in
the image the `sync` job runs.

## One-time setup

1. **Create the project** on your GitLab instance, for example
   `tooark/ci-security-scanner`. Give it a **description** — the catalog
   refuses to publish a project without one.

2. **Seed it** with this file as `.gitlab-ci.yml` at the repository root:

   ```bash
   git clone https://gitlab.example.com/tooark/ci-security-scanner.git
   cd ci-security-scanner
   curl -fsSLO https://raw.githubusercontent.com/Tooark/template-security-scanner/main/catalog-mirror/.gitlab-ci.yml
   git add .gitlab-ci.yml
   git commit -m "chore: add catalog sync pipeline"
   git push
   ```

   `templates/`, `examples/`, `README.md`, `LICENSE` and `VERSION` arrive with
   the first sync — there is no need to copy them by hand.

3. **Mark it as a catalog resource**: _Settings > General > Visibility, project
   features, permissions_ and turn on **CI/CD Catalog project** (Owner role).
   The project becomes findable only after the first release is published.

   Do this before the first tag pipeline runs. The `release` job publishes to
   the catalog only when the toggle is already on; turning it on afterwards
   does not publish releases that already exist.

4. **Create a project access token** with the `write_repository` scope and the
   Maintainer role, so the `sync` job can push commits and tags. Add it under
   _Settings > CI/CD > Variables_ as:

   | Variable             | Value                    | Flags             |
   | -------------------- | ------------------------ | ----------------- |
   | `CATALOG_PUSH_TOKEN` | the project access token | Masked, Protected |

   If the default branch is protected, either mark the variable as protected
   and allow the token to push to it, or drop the protection on the variable.

5. **Allow the token past branch protection**: _Settings > Repository >
   Protected branches_ — the token's user needs push rights on the default
   branch, and _Protected tags_ must allow it to create tags.

6. **Add the weekly schedule.** This is what makes the mirror check for a new
   release by itself: _Build > Pipeline schedules > New schedule_, cron
   `0 6 * * 1` (Mondays at 06:00) on the default branch, **Activated**
   ticked. Or from a terminal, with [`glab`](https://gitlab.com/gitlab-org/cli)
   signed in to the instance:

   ```bash
   glab schedule create --repo tooark/ci-security-scanner \
     --cron "0 6 * * 1" --cronTimeZone "UTC" --ref main \
     --description "Weekly sync with Tooark/template-security-scanner"
   ```

   The schedule runs as whoever created it. If that account is blocked or
   leaves the project, its schedule stops producing pipelines and the mirror
   quietly stops following upstream; another maintainer takes it over with
   **Take ownership** on the same page.

   To check right away instead of waiting for Monday, press the play button
   of the schedule, or _Build > Pipelines > Run pipeline_ on the default
   branch.

7. Optionally set `UPSTREAM_TOKEN` to a GitHub token. It is only needed if the
   instance shares an egress IP with enough other traffic to hit GitHub's
   unauthenticated rate limit of 60 requests per hour.

## Using the published component

Once the first release lands, projects on the instance include it by path:

```yaml
include:
  - component: $CI_SERVER_FQDN/tooark/ci-security-scanner/full-scan@2.0.0
    inputs:
      image: "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
      trivy_severity: "CRITICAL,HIGH"
```

`$CI_SERVER_FQDN` resolves to the instance host, so the same snippet works in
every project without hardcoding the domain. The README and the examples the
mirror publishes carry this include already, with the path of your project in
place of `tooark/ci-security-scanner`.

The version after `@` can also be partial. GitLab resolves it when the pipeline
is created, to the newest version matching it among those published in the
catalog:

| Reference  | Resolves to                     | Use when                           |
| ---------- | ------------------------------- | ---------------------------------- |
| `@2.0.0`   | Exactly that version            | Reproducible pipelines             |
| `@2.0`     | Newest 2.0.x in the catalog     | Automatic patch updates            |
| `@2`       | Newest 2.x.x in the catalog     | Automatic minor and patch updates  |
| `@~latest` | Newest version, a new major too | Never in a pipeline you care about |

These are not tags: the mirror pushes only the full version, and needs no
floating `2` or `2.0` tag to follow the upstream `v2` and `v2.0`. A new patch
reaches `@2.0` and `@2` as soon as its release job publishes it.

The catalog starts at 1.1.0, the first version upstream published as a
release; there is no `@1.0.0` to pin.

### When upstream releases a new major

`sync` publishes 2.0.0 like any other release, and needs no change for it: the
default branch moves to it, and the page of the catalog with it. The projects
that include the component do not. `@1`, `@1.6` and `@1.6.0` keep resolving to
the 1.x releases, which stay in the catalog; only `@~latest` crosses over. A
project moves when someone edits its include, with the
[release notes of 2.0.0](https://github.com/Tooark/template-security-scanner/releases/tag/v2.0.0)
at hand: an include that passes an input the new major removed is refused, and
its pipeline is not created.

A fix to 1.x released after 2.0.0 is published too, by its tag alone.

### The scanner image is not mirrored

`sync` copies the templates and not the image they run. Each release pins a tag
of `ghcr.io/tooark/security-scanner`, so an instance that pulls it from a
registry of its own, through the `scanner_image` input, needs that tag there
before a project moves to the release. Until then the job fails to start, on
the image pull.

The `VERSION` that `sync` writes to the mirror names the tag. From a clone of
the mirror, with docker signed in to that registry, this copies it for every
architecture:

```bash
git pull
. ./VERSION
docker buildx imagetools create \
  --tag "registry.example.com/security-scanner:$SCANNER_VERSION" \
  "$SCANNER_IMAGE:$SCANNER_VERSION"
```

Keep the older tags there for as long as a project includes an older component.

## Updating the mirror's own pipeline

`sync` replaces `templates/`, `examples/`, `README.md`, `LICENSE` and `VERSION`
and nothing else. The `.gitlab-ci.yml` of the mirror is local, so a fix to the
pipeline in this directory does not reach a mirror by itself. When the
[changelog](../CHANGELOG.md) names a change to the catalog mirror, fetch the
file again and commit it:

```bash
cd ci-security-scanner
git pull
curl -fsSLO https://raw.githubusercontent.com/Tooark/template-security-scanner/main/catalog-mirror/.gitlab-ci.yml
git commit -am "chore: update the catalog sync pipeline"
git push
```

That push starts a `sync` on the default branch, which doubles as the test of
the new file. Versions already published are not touched, and the variables,
the token and the schedule stay as they are.

Not touched includes their README. A change to what `sync` writes, such as the
[rewrite of the includes](#what-the-catalog-page-shows), reaches the page of
the catalog with the next release upstream publishes, and the versions from
before it keep the files they were published with.

## Moving an existing mirror to this repository

Until 1.2.0 the templates were released from a repository called
`Tooark/ci-security-scanner`. It has since been renamed
[`Tooark/action-security-scanner`](https://github.com/Tooark/action-security-scanner)
and is the GitHub Action only. A mirror set up back then still has
`UPSTREAM_REPO: "Tooark/ci-security-scanner"`; GitHub redirects that name to
the renamed repository, so its `sync` job finds a release without `templates/`
and fails with `upstream release is missing templates`.

Point it here instead. Either edit `UPSTREAM_REPO` in the mirror's
`.gitlab-ci.yml`:

```yaml
variables:
  UPSTREAM_REPO: "Tooark/template-security-scanner"
```

or leave the file alone and add `UPSTREAM_REPO` with that value under
_Settings > CI/CD > Variables_ — a project variable wins over the one in the
file. Nothing else changes: the versions already published stay as they are,
and the next `sync` publishes every release of this repository that the mirror
has no tag for yet.

## Version mapping

GitHub tags carry a `v` prefix (`v1.0.0`); the catalog expects a bare semantic
version (`1.0.0`). The `sync` job strips the prefix, so upstream `v1.2.3`
becomes catalog version `1.2.3`.

## When a sync goes wrong

| Symptom                                                          | Cause                                                                                                                                                                                                                                                                                                                    |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `CATALOG_PUSH_TOKEN is not set`                                  | The CI/CD variable is missing, or it is protected and the branch is not                                                                                                                                                                                                                                                  |
| `remote: You are not allowed to push code to this project` (403) | The push authenticated as something that cannot push. The runner rewrites the bare project URL to one carrying `CI_JOB_TOKEN`, which is read-only; the pipeline avoids that by pushing to an `oauth2@` URL, so check that was not changed. Otherwise the token lacks the `write_repository` scope or the Maintainer role |
| `You are not allowed to push code to protected branches`         | The token's user lacks push rights on the default branch, or _Protected tags_ do not let it create tags                                                                                                                                                                                                                  |
| The release job succeeds but the catalog stays empty             | The **CI/CD Catalog project** toggle was off when the job ran. Turn it on, delete the release (_Deploy > Releases_) and retry the `release` job; it runs `glab` with `--no-update`, so it fails while the release exists                                                                                                 |
| The release job fails with `Project must have a description`     | Set the description under _Settings > General_ and retry the job. `Project must have a README` and `Project must contain components` mean the tagged commit lacks `README.md` or `templates/`                                                                                                                            |
| `found no release of ... tagged vMAJOR.MINOR.PATCH`              | `UPSTREAM_REPO` names a repository without a published release tagged `vX.Y.Z`; drafts and prereleases do not count                                                                                                                                                                                                      |
| `API rate limit exceeded`                                        | Set `UPSTREAM_TOKEN` to a GitHub token                                                                                                                                                                                                                                                                                   |
| A release is out upstream and the catalog never gets it          | No pipeline ran since. Under _Build > Pipeline schedules_, check that the schedule exists, is **active** and has an owner who can still run pipelines; then press its play button. A `sync` log that opens with `started by 'web', not by a schedule` on every run means no scheduled run ever happened                  |
| The catalog page shows includes of `raw.githubusercontent.com`   | The newest version was published by a `.gitlab-ci.yml` from before the rewrite. [Update the file](#updating-the-mirrors-own-pipeline); the page follows with the next upstream release                                                                                                                                   |
| No pipeline starts for a branch or a tag                         | Expected for any branch but the default one, and for a tag that is not a bare `MAJOR.MINOR.PATCH`: `workflow:rules` leaves both out                                                                                                                                                                                      |
| `sync` sits in _waiting for resource_                            | Another `sync` is running; the two share a `resource_group`. It starts when the first one ends                                                                                                                                                                                                                           |
| A project that moved to a new version fails to pull the image    | Its `scanner_image` points at a registry without the tag that version pins. [Copy it](#the-scanner-image-is-not-mirrored)                                                                                                                                                                                                |
