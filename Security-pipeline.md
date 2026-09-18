# Security pipeline

Six categories, one workflow each, and one check per tool. A check name says the
category on the left and the tool on the right, so a red cross tells you what
failed before you open anything.

## 1. SAST — reading the source

**CodeQL** and **SonarCloud**, deliberately both.

CodeQL is a dataflow engine: it follows a value from where it enters the program
to where it is used, and reports the path. SonarCloud is broader and cheaper, and
it also carries the quality gate, the coverage and the duplication figures.

They overlap, and that is the point: CodeQL finds what a rule engine misses, and
SonarCloud reads the shell scripts, the GitHub Actions workflows and the Python
under `scripts/` that CodeQL does not cover.

**`sonar.sources` is the repository root, not `src`.** Every security issue found
in this repository so far lived in a workflow, a shell script or a Python script.
Scanning `src` alone would have hidden all of them.

## 2. SCA — the dependencies

**Trivy** and **dependency-review**, which answer different questions.

Trivy reads the lockfile as it stands: *do the dependencies we have carry known
CVEs?* It runs on every branch.

dependency-review reads the diff: *does this pull request add one?* A vulnerable
package already in the lockfile makes a clean branch and a bad one look identical
to Trivy, because both report the same finding, already there before the branch
existed.

Dependabot sits behind both, with grouped updates and security updates enabled.

## 3. Secrets — the diff and the history

**gitleaks** over the full history, **Trivy** in `secret` mode over the working
tree, and GitHub's own secret scanning with push protection.

`fetch-depth: 0` matters here. A credential committed and removed the next day
stays readable forever in a public repository, and a shallow clone would never
see it.

Push protection is the only one of the three that acts *before* the secret
reaches GitHub. The other two tell you it is already too late.

## 4. Container and IaC

The container track was dropped: this project deploys a static bundle to Static
Web Apps, and the `Dockerfile` and `nginx.conf` it started with described a path
it never took. They were removed rather than left to rot.

The IaC half lives in the infrastructure repository, where **Trivy** runs in
`config` mode over the Terraform, alongside **tflint**.

## 5. DAST — the running site

**OWASP ZAP**, baseline scan, against the deployed nonprod site.

Baseline rather than a full scan: a bundle of static files has no form to fuzz
and no session to steal, so the active attacks would spend half an hour proving
it.

**Against the deployment, not a build served on the runner.** The security
headers live in `staticwebapp.config.json` and are applied by Static Web Apps
when it serves the page. A plain static server reads none of that, so it would
report all of them missing on a site that has them. A red report on correct
configuration is the fastest way to teach people to ignore a scanner.

Scanning the deployment also covers a failure nothing else would catch: that file
not reaching the root of the uploaded artifact. The build passes, the upload
passes, and every header silently disappears.

**ZAP does not hold the gate.** It reports what its passive rules cover, and it
ships none for `Referrer-Policy`. A green ZAP would have meant "the four headers
I know about are there", read as "the headers are there". The gate is a script
that reads `globalHeaders` out of the configuration and asks for exactly those on
a real request, so adding a header extends the check for free.

## 6. Accessibility — not security, same shape

**axe-core** against the built site, served locally.

It is in this pipeline for one reason: it is a gate on the diff rather than a
report someone reads later. Same idea as the rest, different subject.

axe needs a rendered page. Contrast, landmarks and `alt` attributes only exist
once the page is drawn, so a component test would not answer the same question.

It earned its place on its first run, reporting a `region` violation: the
toolbar's link and buttons sat outside any landmark, leaving a screen reader no
way to skip past them.

## Reading the results

Every job that produces numbers writes them to the run summary in one shape:

```
## <Category> : <tool>

**<status>** : the figures that answer the question

| table |

[link to the detail]
```

The status word comes from Ansible, which is the vocabulary the logs already use,
so the summary page and the log say `ok` and `failed` the same way.

## The three questions

**SAST versus DAST.** SAST reads the source without running it, and sees code
that no request ever reaches. DAST sends HTTP at the running application and sees
nothing of the source, which is why it catches what lives in the server
configuration rather than in a file. On this project DAST found the response
headers; SAST could not have, because they are not in the code.

**SCA versus dependency-review.** State against change. Trivy tells you what you
are carrying, dependency-review tells you what you are about to pick up. A
repository that already has a vulnerable package needs the second to notice a new
one.

**Accessibility in a security pipeline.** It is not security. It is there because
the mechanism is the same: an automated gate on every pull request, failing the
build rather than filing a report. A rule nobody enforces is a rule nobody
follows, whichever subject it covers.
