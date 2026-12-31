# Reusable CI for alien-deps consumers

`.github/workflows/alien-deps.yml` is a reusable workflow that builds the
Alien toolchain your manifest pins, fetches exactly what your committed
`alien.lock` says, checks the graph, and then runs your own build command.
It follows the Alien repository template's `ci.yml` for the runner, the
host tools, the toolchain build, read-only permissions, and SHA-pinned
actions.

One thing belongs at the top rather than in a footnote: this workflow has
not run on GitHub yet. We parsed the YAML locally, syntax-checked every
embedded shell script, and simulated the workflow's own steps against a
real toolchain and a local Git fixture, but a runner is not a laptop, and
the last section lists what the first real run still has to prove. Treat
the first consumer as a pilot.

## What your repository needs first

- A root `alien.sexp` that pins the toolchain with both a version and an
  exact revision, as in `(toolchain (version "0.1.1") (rev "<40-hex>"))`.
  The workflow can't guess a compiler from a version alone, because
  alien-deps has no release index and a version doesn't prove which commit
  produced it.
- A committed `alien.lock` that agrees with that manifest. Run
  `alien-deps lock` where you can review the graph, not in CI. The
  workflow only fetches locked code, and it fails when the manifest and
  the lockfile disagree, toolchain pin included.
- Dependencies the runner can actually reach. Public HTTPS repositories
  are the supported shape today, along with path dependencies whose
  directories live inside your checkout. Private repositories aren't
  supported yet, since the workflow persists no credentials and the tool
  scrubs Git configuration by default, and SSH would still need keys and
  host-key handling that nobody has designed here. An absolute `file://`
  URL from your own machine won't mean anything on a runner either.
- No use of your own for `.alien-deps-ci/`. The workflow checks the tool
  and the toolchains out under that directory and keeps its install prefix
  there.

## Calling the workflow

Pin the workflow to an exact alien-deps commit, then pass that same commit
as `alien-deps-rev`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  build:
    uses: alienlang/alien-deps/.github/workflows/alien-deps.yml@<40-hex-alien-deps-commit>
    with:
      alien-deps-rev: "<40-hex-alien-deps-commit>"
      build-command: |
        LIB_DIRS=$(alien-deps lib-dirs --shell --alien "$ALIEN_BIN" --entry app/main.aln)
        eval "set -- $LIB_DIRS"
        "$ALIEN_BIN" --check-only --caps "$(alien-deps caps --alien "$ALIEN_BIN")" "$@" --file app/main.aln
```

There isn't a release commit to paste into those placeholders yet, which
is part of why this is a pilot. Once there is one, both places get the same
40-hex SHA. The pin appears twice for a reason. The `uses:` line pins the
workflow file, while `alien-deps-rev` pins the source the job checks out
and compiles into the tool, and the workflow refuses a branch or tag name
there rather than letting either one float. You could deliberately pass
different commits to test a new tool against an older workflow, but that
should always be a choice you made on purpose.

The build command in the example is the smallest honest one: it asks the
tool for the verified library roots and the locked capability union, then
compiles one entry file. Most consumers will replace it with their own
Makefile, and that's expected. The command runs in your project directory
with `alien-deps` on `PATH` and four variables set. `ALIEN_DIR` points at
the toolchain checkout, `ALIEN_BIN` at its compiler, `ALIEN_DEPS_CACHE` at
the cache the fetch step filled, and `PROJECT_DIR` at the project. A
Makefile written for the Alien template can usually hand `ALIEN_DIR`
straight through.

## How the toolchain revision gets pinned

There's a bootstrap problem here, and the workflow solves it in the open
instead of hiding it behind a second copy of the pin. Reading your
toolchain revision properly takes alien-deps, because `toolchain-rev` uses
the strict manifest parser and won't be fooled by a `(rev ...)` that
belongs to a dependency. Building alien-deps takes an Alien toolchain,
though, so the job can't start from your manifest alone.

1. The job reads `ALIEN_REV` from the alien-deps commit you pinned. That's
   the toolchain alien-deps itself was developed and tested against, and
   the template CI already knows how to build it.
2. With that bootstrap toolchain built, the job compiles alien-deps to a
   native binary through `make install` and puts it on `PATH`.
3. The binary prints your manifest's toolchain revision with
   `alien-deps toolchain-rev`. The job validates the shape of that output
   before it checks anything out.
4. When your revision matches the bootstrap revision, the job reuses the
   toolchain it already has. When the revisions differ, it checks
   `alienlang/alien` out again at yours and builds that one too.

Two consequences are worth knowing before you adopt this. First, a consumer
that pins a different toolchain pays for two Alien builds, which is why the
job's default timeout is higher than the template's. Keeping your pin in
step with alien-deps is the cheap path today, and a prebuilt toolchain
with its own trust story is the real fix later. Second, `toolchain-rev`
reads the manifest alone, but that doesn't let an unlocked toolchain
through. The fetch step checks the manifest against `alien.lock`, pin
included, so a manifest edit that was never locked fails the job.

The workflow still can't prove that your declared version and your revision
belong together. Nobody can, without a release index. When the built
compiler reports a release version, `check` compares it against the pin and
fails on a mismatch; a development build reports no release, so that
particular cross-check simply has nothing to compare.

## Cache restore and offline locked fetching

The fetch step is one command, and the tool does the interesting part per
package. A verified cache entry wins, a miss fetches the exact locked
commit and verifies it against the locked content hash, and nothing
resolves a ref or edits the lockfile along the way. You don't branch on
whether a cache restore hit, because a partially warm cache is the normal
case and the tool already handles it package by package.

The reusable workflow doesn't restore a GitHub cache yet, and it would be
easy to miss that, so here it is plainly. The Alien template contains a
verified SHA pin for `actions/checkout` and no pin for a cache action, and
inventing one from memory would defeat the point of pinning actions by SHA.
On a GitHub-hosted runner, every run therefore starts with an empty cache
and fetches the locked graph over the network. The `cache-dir` input and
the fetch logic are ready for a restore step, and a self-hosted runner
whose cache directory persists can already use them as they stand.

When somebody with GitHub access adds that step, it belongs inside this
reusable job, after the consumer checkout and before the fetch. A cache
restored in another job of the calling workflow wouldn't be on this job's
filesystem at all. The shape to use looks like this, with the action pinned
by a SHA verified at the time:

- Cache the dependency cache directory alone, `.alien-deps/cache` by
  default. The toolchain and the tool's install prefix don't belong in
  this cache, since they answer to different pins.
- Key the cache on the operating system and the lockfile's hash, as in
  `alien-deps-v1-${{ runner.os }}-${{ hashFiles('alien.lock') }}`, adjusting
  the path when your project lives in a subdirectory. An exact hit then
  means the cache was saved for this graph.
- Add a prefix in `restore-keys` only when the job may fetch online. An
  older cache will hold most packages and the bare mirrors behind them,
  and the fetch will get the rest. A strictly offline job should take the
  exact key or nothing, since an older graph's cache is likely to miss the
  packages that changed.

Restoring a cache isn't trusting it. Entries are keyed by content hash, and
the tool re-verifies every file against its index and the package against
the lockfile before a build sees a path, so a tampered tree that agrees with
its tampered index still fails. Bare mirrors get their configuration
rewritten by the tool on every use, and staging left by a crashed run gets
ignored. What a poisoned cache can do is waste your time: a corrupt entry
stops a locked run instead of being quietly replaced, so the fix is to evict
that cache or change the key, not to teach CI to repair entries it can't
verify.

The `offline` input adds `--offline` to the fetch. With a warm cache, every
package comes from the cache or from a local path inside the checkout, and
a package that isn't there is an error naming the commit and hash it wanted.
That's a useful guarantee about dependencies, and it isn't a claim that the
whole job runs offline. Checking out repositories and installing host tools
still need the network before the fetch ever starts. We verified the
dependency half locally by copying a cache into a fresh checkout, removing
the Git remote entirely, and watching the offline locked fetch and
`lib-dirs` succeed from the restored cache while an empty cache failed
cleanly.

## Inputs, and what the job will do with them

- `alien-deps-rev` and `build-command` are required, as shown above.
- `project-dir` defaults to the repository root. It must stay inside the
  checkout, and it's where the build command runs.
- `cache-dir` defaults to `.alien-deps/cache` at the repository root. An
  absolute path makes sense only on a runner where that directory persists
  between jobs.
- `offline` defaults to false, and `run-check` defaults to true. Turning
  the check off can be reasonable for a very large graph, where 60 seconds
  per module is a bound rather than a promise, but then nobody is compiling
  each module under its declared capabilities, and the design's caveats
  about what the check can see apply either way.
- `fetch-depth` defaults to 1 for your checkout. Raise it when your build
  genuinely needs history; alien-deps doesn't.
- `timeout-minutes` defaults to 60, mostly for the two-toolchain case.

## Trust and permissions

The job runs with `contents: read` and no secrets, and every checkout sets
`persist-credentials: false`. Your build command is still your code, your
tests, and dependency source compiled into your program, so a caller that
triggers this on pull requests is making the usual decision about running
pull-request code. Keeping the token read-only and the secrets absent is
what makes that decision a reasonable one.

Fetching itself runs no dependency code at all. The check step deserves a
moment's thought, though, because checking is compilation and compilation
runs dependency macros in the compiler's sandbox, under the compiler's
budgets and a 60-second timeout per module. A clean check also proves less
than it feels like: private unreachable functions get shaken out before the
capability pass, and a macro from a package that declares nothing can still
expand into effects at your call site. [design.md](design.md) states those
limits precisely, and CI doesn't soften them. Pinning by commit and content
hash, plus re-verifying the cache before every use, is what makes the code
you reviewed the code you keep building.

Pinning has edges here too. Actions are pinned by SHA, the tool and both
toolchains by exact commit, and dependencies by commit and hash. The runner
image still moves within `ubuntu-24.04`, and `apt-get` installs whatever
host tools that image's repositories offer that day. Expect the same source
and the same checks on every run, not a byte-for-byte reproducible machine.

## What hasn't run yet

No GitHub run has exercised this workflow, so the hosted parts are written
from the repository template's CI, not from experience with this file. The first pilot still has to prove a real checkout of a pinned
alien-deps commit, the host-tool install, `make bootstrap` and the toolchain
build on a runner, the conditional second toolchain, and the outputs and
`PATH` handling that connect the steps. The private-dependency story and
the cache restore step don't exist yet, as described above.

What we did verify happened locally, with a release toolchain and a local
Git fixture standing in for the checkouts:

- The YAML parses, and every embedded shell script passes a bash syntax
  check.
- The input validation, bootstrap revision reading, tool installation,
  toolchain-rev step in both its matching and differing branches, locked
  fetch, verify, check, and the example build command all ran and passed,
  using the scripts extracted from the workflow rather than copies of them.
- An offline locked fetch from a restored cache succeeded after the remote
  was removed, and an empty cache failed with the package, commit, and hash
  in the message.

The honest summary is that the logic is tested and the hosting isn't. Run it
on a pilot repository whose failure would be informative rather than
expensive, and expect to fix runner details in the first few attempts.
