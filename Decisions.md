# Decisions

The choices that are not obvious from reading the code, and what they cost.

## CI analysis instead of SonarCloud's Automatic Analysis

Automatic Analysis cannot read a coverage report and ignores most of
`sonar-project.properties`. This project showed no coverage at all until the scan
moved into GitHub Actions.

The cost is a `SONAR_TOKEN` secret, and Automatic Analysis has to stay off: the
two modes refuse to coexist.

## Dependabot runs do not scan with Sonar

GitHub hands a Dependabot run its own secret store, so that a malicious
dependency cannot reach the repository's real secrets. That store is empty here,
`SONAR_TOKEN` arrives blank, and the scanner stops on "Not authorized".

The scanner step is skipped on those runs rather than the token being copied into
a store dependency code can read. Everything else still runs, and the branch is
scanned for real once it lands.

The **step** is skipped, not the job: a skipped caller job publishes no nested
check, so a required check would sit pending forever.

## Third-party actions are pinned to a commit SHA

A Git tag is mutable. Whoever owns the action repository can move `v3` onto
different code at any time, and the workflow would pick it up silently. The
trailing comment keeps the version readable.

`actions/*` stays on tags: GitHub owns those repositories.

## `npm ci --ignore-scripts`

Every `postinstall` in the tree would otherwise run with the job's credentials.
Five packages here declare one, and each resolves its binary through prebuilt
`optionalDependencies` instead.

## One composite action for the Node setup

`.github/actions/setup-node-app` holds `setup-node` plus `npm ci`, used by three
workflows. The point is not the saved lines: `--ignore-scripts` is a security
decision, and the fourth workflow that needs Node is the one that quietly does
without it.

**The checkout stays in each workflow.** A local action is read from the working
directory, so `actions/checkout` has to have run before the action file exists on
the runner at all.

## Seed migrations are excluded from duplication detection only

Twelve Flyway seed files supplied 5384 of 5408 duplicated lines: hundreds of
`INSERT` statements that are identical because that is what data looks like. The
reported rate was 66.4% for a codebase whose Java duplicates twenty-four lines.

`sonar.cpd.exclusions` removes them from the copy-paste detector and from nothing
else. Every other rule, security included, still reads them.

## CSP keeps `style-src 'unsafe-inline'`

Angular writes component styles into `<style>` elements at runtime, so removing
it leaves the application unstyled. The usual answer is a per-request nonce,
which needs a server that generates one; Static Web Apps serves files.

`script-src` stays `'self'` with no `unsafe-inline` and no `unsafe-eval`, which
is where it matters.

## One ruleset, no classic branch protection

Both were active on `main` and they disagreed. The classic protection still
required a check that had been renamed, and its `strict` flag forced a
back-merge before every promotion. Two overlapping mechanisms, and neither error
message said which one was talking.

The ruleset is now the only source.

## Promotions are merge commits, feature branches are squashed

A `feat/*` branch squashes into `develop`: its intermediate commits are noise.

A `develop` to `main` promotion merges: squashing it would cut the link between
two long-lived branches, and git would stop being able to tell what `main` has.

**Every promotion needs a back-merge.** Dependabot sends security updates to the
default branch, ignoring the `target-branch: develop` in the configuration, so
`main` receives fixes `develop` does not have. Skipping the back-merge leaves a
long-lived branch behind on a security patch.
