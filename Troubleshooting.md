# Troubleshooting

Failures this repository has actually had, and what the error message did not
say. Most of them are silent: the symptom is something no longer happening.

## Pull requests block and no run appears

Two settings, neither of which reports anything.

```bash
gh api repos/<owner>/<repo>/actions/workflows --jq '.workflows[] | "\(.name) \(.state)"'
gh api repos/<owner>/<repo>/code-scanning/default-setup --jq .state
```

A workflow in `disabled_manually` never runs, so its required checks never
report and the pull request waits forever.

The **CodeQL default setup** is the usual reason someone disabled it. With both
it and an advanced CodeQL workflow enabled, GitHub refuses the second one's
results:

```
CodeQL analyses from advanced configurations cannot be processed
when the default setup is enabled
```

The default setup has to stay `not-configured` here: the ruleset requires
`sast / CodeQL`, which comes from the advanced workflow.

## Nothing deploys any more, with no error

`cd.yml` triggers on `workflow_run: workflows: [CI]`, which matches the workflow
**name**. Renaming `name:` in `ci.yml` without updating that list leaves the
trigger waiting for a workflow that no longer answers to that name.

## SONAR_TOKEN is empty on a Dependabot pull request

```
ERROR Not authorized or project not found. Please check the 'SONAR_TOKEN'
environment variable, the 'sonar.projectKey' and 'sonar.organization' properties
```

The project key is fine. GitHub gives Dependabot runs a **separate secret
store**, so a malicious dependency cannot reach the real secrets. That store is
empty here, so the scanner receives nothing.

The scan is skipped on those runs. See [Decisions](Decisions).

## The quality gate blocks a security fix

The check was required, the Dependabot pull request carrying four high-severity
fixes could not pass it, and the fixes sat there. Worth knowing that a gate can
block the thing it exists to protect.

## npm ci fails outside CI

```
npm error Conflicting peer dependency: vitest@4.1.11
npm error   peerOptional vitest@"^4.0.8" from @angular/build
```

npm 11, shipped with the Node version in `.nvmrc`, resolves it. npm 10 refuses.
The manifest now asks for the version `@angular/build` declares, which the
builder was running anyway.

Use the Node version in `.nvmrc`.

## axe cannot start Chrome

```
session not created: This version of ChromeDriver only supports Chrome version 153
```

The `chromedriver` npm package resolves a version of its own. GitHub runners ship
Chrome and a matching driver under `$CHROMEWEBDRIVER`, which the accessibility
script points at.

## A pull request is BEHIND and will not merge

`main` carries commits `develop` does not: the promotion merge commits, and any
Dependabot **security** update, which goes to the default branch whatever
`target-branch` says.

Open a back-merge from `main` into `develop`. Do it after every promotion, or the
gap reopens on the next security update.

## ZAP reports headers that are there

Only if it is pointed at a build served on the runner. The headers come from
`staticwebapp.config.json`, applied by Static Web Apps. The scan targets the
deployment for that reason.

## Two protections disagreeing

`main` had a ruleset and a classic branch protection at the same time. The
classic one still required a renamed check, and its `strict` flag forced a
back-merge before every merge. Neither error message said which mechanism was
talking.

```bash
gh api repos/<owner>/<repo>/rules/branches/main
gh api repos/<owner>/<repo>/branches/main/protection
```

The second should return 404. The ruleset is the only source.
