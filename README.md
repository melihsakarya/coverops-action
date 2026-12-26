# CoverOps GitHub Action

One step for the CI questions CoverOps answers, and for closing the run:

| `command` | Question | Exit |
|---|---|---|
| `select` | Which tests can this change not reach? | 0; the answer is in the outputs, and `mode` is `all` when CoverOps cannot be reached; 2 misconfigured |
| `split` | Which tests does this matrix job run, by duration? | 0; `tests` is empty when CoverOps cannot be reached (run everything); 2 misconfigured |
| `verdict` | Did anything fail that is not in quarantine? | 0 green, 1 a real failure, 2 no reports |
| `gate` | Did the tests cover the code this change touched? | 0 pass, or fail under an advisory rule; 1 a blocking rule failed; 2 misconfigured |
| `finish` | Every test job is done: close the run. | 0 closed (or a monitoring window, left open); 2 misconfigured, unknown run or unreachable |
| `upload-spool` | Send the verdicts a runner plugin saved while CoverOps was unreachable. | always 0; what is still undelivered is a warning and stays saved |

The action installs the CLI from your own CoverOps address
(`/v1/agents/artifact/cli`), so the CLI always matches the server it talks
to, in the cloud or on your own servers. It fetches the base branch itself;
the change is the commits between the pull request's base and HEAD.

## Use it

Two values, under **Settings → Secrets and variables → Actions**: the variable
`COVERAGEOPS_ENDPOINT` (your CoverOps address) and the secret
`COVERAGEOPS_TOKEN` (an agent token of the project).

GitHub gives no secrets to a pull request that comes from a fork, so the token
is empty there and the step fails. Skip it for forks, and judge the change
after the merge:

```yaml
        if: github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository
```

Reference it by its major version; `v1` moves with fixes, a full tag
(`v1.0.0`) pins one release:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with: { fetch-depth: 0 }

      # pytest, JUnit 5 and TestNG select inside the runner; nothing else needed:
      - run: pytest --coverops-select --junitxml=reports/pytest.xml || true
        env:
          COVERAGEOPS_ENDPOINT: ${{ vars.COVERAGEOPS_ENDPOINT }}
          COVERAGEOPS_TOKEN: ${{ secrets.COVERAGEOPS_TOKEN }}
          COVERAGEOPS_BASE: origin/${{ github.base_ref }}

      # Fail the build on real failures only; quarantined tests still ran.
      - uses: melihsakarya/coverops-action@v1
        with:
          command: verdict
          endpoint: ${{ vars.COVERAGEOPS_ENDPOINT }}
          token: ${{ secrets.COVERAGEOPS_TOKEN }}
          junit: reports

      - uses: melihsakarya/coverops-action@v1
        with:
          command: gate
          endpoint: ${{ vars.COVERAGEOPS_ENDPOINT }}
          token: ${{ secrets.COVERAGEOPS_TOKEN }}
          comment: true   # one pull request comment, rewritten on every push
          args: --min-changed 80
```

The gate tells CoverOps what the build is: the pull request's own branch
(or the pushed one), its head commit, and the `service` and `suite` inputs
when you set them (else `COVERAGEOPS_SERVICE` / `COVERAGEOPS_SUITE`). The
narrowest rule on the Quality gate screen covering them judges the build; a
rule set to write the verdict onto the commit does so on that head commit,
using the repository token connected in CoverOps. A rule marked advisory
reports its verdict, posts a passing status whose description says what fell
short, and exits 0; only a blocking rule fails the job.

With `comment: true` the gate writes one comment on the pull request and
rewrites it on every push: changed-code coverage, the changed lines no test
ran, and for each failed test what kind of red it is (code change, test
changed, environment, flaky…) with the commit and lines behind a code change.
The job needs `permissions: { pull-requests: write, statuses: write }`.
The commit status is posted as `coverops/changed-code-coverage`, and for now
also under the old name `coverlens/changed-code-coverage`, so branch
protection rules that require the old name keep working. Move them to the
new name, then set `COVERAGEOPS_STATUS_LEGACY=off` to stop the old one.
When the rule that judged the build writes its verdict onto the commit, its
`coverops/<rule name>` status is the only one: the action posts neither of
these, so require the rule's name instead.

For any other runner, ask for the skip list and hand it to the runner:

```yaml
      - id: select
        uses: melihsakarya/coverops-action@v1
        with:
          command: select
          endpoint: ${{ vars.COVERAGEOPS_ENDPOINT }}
          token: ${{ secrets.COVERAGEOPS_TOKEN }}
          ignore: "docs/**,deploy/**"

      # outputs.mode is "subset" or "all"; outputs.skip is one suite::name per
      # line and empty when everything must run.
      - run: ./run-tests.sh --exclude-file <(echo "$SKIP")
        env:
          SKIP: ${{ steps.select.outputs.skip }}
```

Jest, Vitest, Playwright, Cypress and the JUnit 5 / TestNG integrations in the
Java agent jar skip inside the runner: write the list to a file and point
`COVERAGEOPS_SKIP_FILE` at it, with `@coverageops/jest`'s environment,
`@coverageops/vitest/setup`, `@coverageops/playwright`'s `selectionSkip`,
`@coverageops/cypress/support`'s `selectionSkip()` or the JUnit extension /
TestNG listener in place (their READMEs):

```yaml
      - run: |
          printf '%s\n' "$SKIP" > "$RUNNER_TEMP/skip.txt"
          COVERAGEOPS_SKIP_FILE="$RUNNER_TEMP/skip.txt" npx playwright test
        env:
          SKIP: ${{ steps.select.outputs.skip }}
```

GitHub Enterprise Server without access to github.com: copy `action.yml` to
`.github/actions/coverops/action.yml` in your repository and use
`uses: ./.github/actions/coverops` instead; it is the same file.

On a `pull_request` run, `actions/checkout` checks out the merge commit
GitHub makes (`refs/pull/N/merge`). That commit is in no branch, so the CLI
and the runner plugins measure the change to the pull request's own head
instead: its commits since the merge base with the base branch.

## Finishing the run

The runner plugins (Jest, Vitest, Playwright, Cypress, WebdriverIO, pytest,
Robot Framework, JUnit 5, TestNG) finish the run they reported into when
their session ends. Each joins the run as one session; the server closes the
run once every session that joined has finished, and with Playwright's,
Jest's or Vitest's `--shard`, once every shard has. So a single test job, or
shards that start together, needs nothing here.

A matrix the runners cannot see (a job that may start after the others have
finished, several tools sharing one run) is closed once, at the end. Turn the
plugins' finish off and add a job after every test job:

```yaml
env:
  COVERAGEOPS_FINISH_RUN: "false"   # the runners report, the last job finishes

jobs:
  e2e:
    strategy: { matrix: { shard: [1, 2, 3] } }
    # …runs the tests with the plugin…
  api:
    # …

  coverops-finish:
    needs: [e2e, api]
    if: ${{ !cancelled() }}
    runs-on: ubuntu-latest
    steps:
      - uses: melihsakarya/coverops-action@v1
        with:
          command: finish
          endpoint: ${{ vars.COVERAGEOPS_ENDPOINT }}
          token: ${{ secrets.COVERAGEOPS_TOKEN }}
```

The run key is the workflow's `GITHUB_RUN_ID`, the one the runners and agents
use. The verdicts decide the outcome: any failure is failed, else any pass is
passed, else aborted; `status: aborted` (say, from an `if: cancelled()` job)
can only make it worse. Finishing twice changes nothing, a failed run is
never made passed, and a coverage-monitoring window opened in the dashboard
is never closed this way. Instead of turning the finish off you can also tell
each runner how many sessions there are with `COVERAGEOPS_RUN_PARTS`.

## When CoverOps is unreachable

The runner plugins retry their calls (5 tries, honouring `Retry-After`, up
to 120 s for the verdicts). Verdicts that still cannot be delivered are saved
to a spool file in the job's temp directory (or `COVERAGEOPS_SPOOL_DIR`),
never with the token, and the run waits open for them. Send them in a later
step of the same job:

```yaml
      - run: npx playwright test
      - uses: melihsakarya/coverops-action@v1
        if: ${{ always() }}
        with:
          command: upload-spool
          endpoint: ${{ vars.COVERAGEOPS_ENDPOINT }}
          token: ${{ secrets.COVERAGEOPS_TOKEN }}
```

It sends the files in the order they were written (a run's verdicts before
its finish), deletes each one CoverOps accepts, and leaves the rest for a
later try. It never fails the job.

## Observe before you skip

`observe: true` asks the same question, records the answer under the run
key (the workflow run id) and skips nothing: `outputs.skip` stays empty and
`outputs.mode` is `observe`. The pytest plugin (`--coverops-observe`) and the
JUnit/TestNG agent (`COVERAGEOPS_SELECT=observe`) do the same inside the
runner. When the run's results arrive, the dashboard's **Test selection**
page shows, measured on that run, whether any test selection would have
skipped failed and how much test time skipping would have saved. Run it for
a while, until the window holds runs that failed for real reasons, before
acting on the skip list.

## A time budget, or another target

When even the safe selection is too slow for the pipeline, give it a target:

```yaml
      - uses: melihsakarya/coverops-action@v1
        with:
          command: select
          endpoint: ${{ vars.COVERAGEOPS_ENDPOINT }}
          token: ${{ secrets.COVERAGEOPS_TOKEN }}
          time: 15m        # or target: time:15m
```

| `target` | What runs |
|---|---|
| `time:15m` (or the `time` input) | at most 15 minutes of measured test time |
| `percent-time:40` | at most 40% of the whole suite's measured test time |
| `confidence:90` | the smallest risk-ranked cut of the impacted tests that kept 90% of the project's failing observed runs red |
| `60%` | at most 60% of the safe selection's own test time |

What is never cut: tests that failed recently, whose own file changed, that
have no footprint, or that are new. Then the floor: the cheapest set of
impacted tests that still reaches every changed line any footprint reaches —
also never cut, unless `allow-below-floor: true`. The rest of the impacted
tests are ranked by risk (failure history 50%, share of the change reached
35%, deferrals since the test last ran 15% by default; a project's writers
can change the weights on the Test selection page), and what is cut is
skipped with reason `over_budget` and a `why`, which the step summary lists.
The test deferred most often (five times or more since it last ran) runs
whatever the target, so the same tests cannot be put off forever. If the
floor alone is over a time target it runs anyway, and the step summary says
so.

`confidence` is measured on the project's own observation-mode runs: of the
runs that had a new failure, how many a cut at that depth of the ranking
would still have turned red. Until 10 such runs exist (last 90 days, ranked
with the current weights), a confidence target runs only the floor and the
summary says so; if even the whole safe selection caught less than asked,
nothing is deferred. Keep a share of pipelines on `observe: true` (a nightly
run is enough) so that history stays fresh.

## File or line granularity

The project's setting (Test selection page, default `file`) decides whether a
test runs because it ran any line of a changed file or only because it ran a
changed line. `granularity: line` or `granularity: file` overrides it for one
run:

```yaml
      - uses: melihsakarya/coverops-action@v1
        with:
          command: select
          endpoint: ${{ vars.COVERAGEOPS_ENDPOINT }}
          token: ${{ secrets.COVERAGEOPS_TOKEN }}
          granularity: line
```

Line granularity reads lines only against the merge base, and only from
footprints measured at that commit; every file it cannot map exactly — a
footprint from another revision, added or deleted lines outside a known
function, a renamed or new file, a merge in the branch, Azure DevOps (no
patches) — is read by file, and the step summary counts how many files fell
back and why. At file granularity the summary says how many tests line
granularity would also have skipped, so you can judge the switch first.

## What it saved

Every select call that carries the run key (the action sends the workflow
run id) is recorded. The dashboard's **Test selection** page then shows, per
calendar month, the test time the runs that acted on the answer saved: each
skipped test priced at its own average measured duration in that month and
the 30 days before, against the measured time of what the runs actually ran
(share = saved / (ran + saved)). Time saved by the safe selection and time
saved by a budget are shown apart, next to the same months' observation
recall. Runs whose results never arrived and tests never measured are left
out rather than estimated. It is test time, not wall-clock: tests that run in
parallel still count one by one.

## Splitting the suite across a matrix

`command: split` gives each job of a matrix its share of the suite, by recent
duration. Give it the runner's own list (`tests-file`, one `suite::name` per
line) so every test lands in exactly one job, or `tool` to split the tests
CoverOps saw that runner report:

```yaml
jobs:
  test:
    strategy:
      matrix:
        shard: [1, 2, 3, 4]
    steps:
      - uses: actions/checkout@v7
      - run: npx playwright test --list --reporter=json | node list-tests.js > tests.txt
      - uses: melihsakarya/coverops-action@v1
        with:
          endpoint: ${{ vars.COVERAGEOPS_ENDPOINT }}
          token: ${{ secrets.COVERAGEOPS_TOKEN }}
          command: split
          shards: 4
          index: ${{ matrix.shard }}
          tests-file: tests.txt
      - run: npx playwright test   # selectionSkip() skips the other jobs' tests
```

The step writes the other jobs' tests to a skip file and points
`COVERAGEOPS_SKIP_FILE` at it (adding a selection's skips when an earlier step
set one), sets `COVERAGEOPS_RUN_PART=i/N` and `COVERAGEOPS_RUN_PARTS=N` so the
run closes once all N jobs have finished, and outputs `tests` (this job's) and
`skip`. Every job of the workflow run reads the same plan. Inputs: `shards`,
`index` (from 1), `tests-file` or `tool`, `by` (`test` or `suite`).

With the Playwright, Jest, Vitest, pytest, JUnit 5 or TestNG integrations you
can skip this step and set `COVERAGEOPS_SPLIT: ${{ matrix.shard }}/4` on the job
instead: the integration asks for the plan itself.

## What may be skipped

Only tests whose recorded footprint misses the change. At file granularity
(every project's default) that means the test ran no line of any changed
file; at line granularity, that it ran none of the lines the change replaced,
read at the merge base. A test written since the last run, a test with no
footprint, a test whose own file changed and a test that failed recently
always run. When the change cannot be read in
full, or touches code no agent measures, `mode` is `all` and the step summary
says why.

A periodic full run keeps selection honest: set it on the dashboard's Test
selection page (every N selections, and/or at least every H hours). When one
is due, `mode` is `all` with reason `scheduled_full_run`; footprints are
refreshed and anything selection would have skipped is seen to pass or fail.
It counts the answers runners record with their run key, and leaves
observation mode alone.

Code no test has executed yet is the one place footprints are silent. When
the project has a code map (built from the source the agents upload) and it
places every such file, the tests that run the files depending on it run
instead of everything (reason `graph_reach`). The map only ever adds tests;
a file it cannot place, or whose dependents no agent measures, still means a
full run.

The answer and the pull request comment also name the user flows the change
reaches: the entry routes (`POST /api/orders`) of the recorded requests that
ran the changed code, with how many tests went through each.

Inputs reach the scripts as environment variables, never as script text, so a
branch name or an input value cannot run as a command.

## License

This action (`action.yml` and this README) is licensed under the
[Apache License 2.0](LICENSE). The CoverOps CLI it installs and the CoverOps
service are covered by their own terms. "CoverOps" is a trademark; the license
does not grant use of it (Apache-2.0, section 6).
