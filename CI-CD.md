# CI/CD

Both applications are built, scanned and deployed the same way, by design. This
page covers what they share, where they differ, and why each difference is a
decision rather than an omission.

The per-repository detail lives in [Pipeline reference](Pipeline-reference) for
the front end and [Backend pipeline](Backend-pipeline) for the back end.

## What both repositories share

**One workflow file per category, called from one entry point.** Each file is
named after a category, each job after the tool, and a check therefore reads
`category / tool`. Adding a scanner means adding a file, not growing an existing
one.

**Workflows hold wiring, scripts hold logic.** Anything with a branch or a loop
lives under `scripts/workflows/`, so it can be read, run and debugged outside
GitHub. Both repositories carry the same `scripts/workflows/lib.sh`, byte for
byte: the same reporting vocabulary borrowed from Ansible, `ok`, `changed`,
`skipping`, `unreachable`, `fatal`, and the same `PLAY RECAP`. A job reads the
same in either repository.

That contract is what makes `skipping` available as a distinct answer, which
turns out to matter a great deal. See the deployment gate below.

**No stored Azure credential.** Both sign in with OIDC. The workflow proves
which repository, branch and environment it runs from, and Azure returns a token
that dies with the job. `bootstrap-oidc.sh` in the infrastructure repository
trusts three subjects per repository:

| Subject | Covers |
| --- | --- |
| `ref:refs/heads/main` | anything running on `main`, including a job with no environment |
| `pull_request` | pull request runs |
| `environment:nonprod` | any job declaring `environment: nonprod` |

The Azure client, tenant and subscription ids are **repository** variables, not
environment ones, so a job can sign in without declaring an environment. The
deployment gate relies on that.

**Third-party actions are pinned to a commit**, with the version in a trailing
comment. Actions under `actions/` and `github/` keep their tags: they are owned
by GitHub, and pinning them buys little against the churn it costs.

## Where they differ, and why

### The back end has no separate lint or format check

`./mvnw verify` runs compilation, tests and the static checks in one Maven
lifecycle. Splitting them into their own workflows would mean starting Maven
three times, restoring the same dependency cache three times, to answer what it
already answers once. The front end has them apart because `npm run lint`,
`npm run format:check` and the test run are three separate commands anyway.

### The back end has one entry point, the front end has two

This is the difference worth understanding, because it looks like an
inconsistency and is not.

The back end must deploy **the exact jar the tests ran against**. Deploying a
different build would make the tests prove nothing about what is running. That
jar travels as a GitHub artifact, and an artifact belongs to its run. Keeping
`deploy` in the same workflow as the checks is what allows:

```yaml
needs: [quality, secrets, sca, sast]
```

which GitHub enforces itself.

The front end **rebuilds the site at deployment time**, because some values are
only known then: the backend URL and the API key read from the Key Vault. It has
nothing to carry between runs, so it can afford a second workflow triggered by
`workflow_run` when CI completes on `main`.

That second workflow is not free. `workflow_run` fires whatever the outcome, a
failed CI included, so the guard `needs:` gave for nothing has to be written by
hand:

```yaml
if: >-
  github.event_name == 'workflow_dispatch' ||
  github.event.workflow_run.conclusion == 'success'
```

It also always runs the copy of the file on the **default branch**, so a change
to `cd.yml` cannot be tested on a branch: its first real execution is after the
merge. And a `workflow_run` run is not attached to the pull request, so it can
never be a required check.

In short: the back end keeps a guarantee GitHub provides, the front end buys
flexibility and pays for the guarantee in hand-written conditions. Neither is
the wrong choice for its constraints.

## The deployment gate

The Azure environment is created and destroyed between sessions to stop it
costing anything when nobody is using it. That makes an absent environment a
**normal state**, not a failure.

Both pipelines used to treat it as fatal. The back end resolved its target
inside the deploy job and exited 1 on

```
No web app tagged component=backend, project=simplon-quiz.
```

which painted a whole run red for an environment nobody had built. The front end
behaved the same way through `find-targets.sh`.

Both now answer that question in a `target` job, ahead of the deployment:

| What it finds | What it reports | What deploy does |
| --- | --- | --- |
| nothing tagged `project=simplon-quiz` | `skipping` | skipped, run stays green |
| a resource that exists but is wrong, such as a stopped web app | `fatal` | not reached, run red |
| Azure does not answer | `unreachable` | not reached, run red |
| a healthy target | `ok` | deploys |

Only absence is normal. Everything else still fails as loudly as before, which
is the point: a green check that guarantees nothing is worse than a red one.

`target` deliberately carries **no** `environment:`. The `nonprod` environment
holds a required reviewer, and asking someone to approve a deployment before
knowing whether there is anything to deploy to would be asking them to approve
nothing. The question is answered first, the gate comes after. This works
because, as noted above, the Azure ids are repository variables and
`refs/heads/main` is a trusted subject in its own right.

## The approval gate

`nonprod` requires a reviewer on both application repositories. A deployment
waits for a human before touching Azure.

Two honest limits. Repository administrators can bypass it, and self-review is
permitted, so on a solo project the same person merges and approves. It is a
deliberate pause, a moment to see what is about to ship, not a four-eyes
control.

## Who triggers what

The infrastructure repository is the conductor. Its `Makefile` dispatches the
deployment workflow of each application repository by `workflow_dispatch`, so
one command builds the environment and deploys both applications into it.

| Target | Dispatches |
| --- | --- |
| `make backend` | `ci-cd.yml` in `capstone-quiz-backend` |
| `make frontend` | `cd.yml` in `capstone-quiz-frontend` |

The workflow file name is therefore a public interface. The front end renamed
`ci-cd.yml` to `ci.yml` and `cd.yml` when it split its pipeline, and `make
frontend` kept dispatching the old name until it was fixed. `make doctor` checks
exactly this: that each named workflow still exists and still declares
`workflow_dispatch`.
