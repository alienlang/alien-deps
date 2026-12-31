# alien-deps: design for a source package manager

Status: experimental design, format 1 draft. Nothing here is stable yet.
Names, fields, and command spelling may change before a first release, and
a package that works with this draft may need manifest edits later.

## Why this exists

Alien keeps the compiler, runtime, general-purpose standard library, and
their tests in `alienlang/alien`. Products and vertical work live in side
repositories such as `alien-harness`, `alien-migrate`, and `mobileos`.
Today a side repository pins Alien with a raw commit SHA in `ALIEN_REV`,
and there is no supported way to depend on an Alien library at all. A
community author can publish Alien source, but a consumer has only bad
options: vendor a copy, add a submodule and hand-write `--lib-dir` flags,
or ask for the code to enter the standard library.

The repository topology plan already calls for a minimal declarative
`alien.sexp` manifest and `alien.lock` lockfile to replace raw `ALIEN_REV`
pins before more code moves out of the monorepo. `alien-deps` extends that
plan rather than competing with it. One manifest format covers a package,
its toolchain pin, and its dependencies, whether the dependency is an
official side repository or a community library in a repository its author
controls. There is no central registry, no index to apply to, and no
official endorsement implied by using the format.

## The short version

- A package is Alien source in a directory with an `alien.sexp` at its
  root. It exposes namespaced `.aln` modules from one library directory.
- Dependencies come from a local path (root manifest only) or a Git
  repository. The lockfile pins a Git dependency by exact commit plus a
  SHA-256 content hash of the whole package tree, and a path dependency
  by content hash alone, since a directory has no commit to pin.
- Resolution picks exactly one version of each package name. It does not
  search version ranges and it does not backtrack. Two different
  requirements for one name are a clear error unless the root manifest
  overrides them explicitly.
- The tool fetches and verifies source into a content-addressed cache,
  then prints deterministic `--lib-dir` flags for the compiler. The
  compiler does not change, and using the tool needs no compiler change.
- Locking and fetching never run install scripts, build hooks, Git
  hooks, or any code from a dependency. Git is the only external program
  those commands call. The separate `check` command does invoke the
  Alien compiler on dependency source, macros included, and the trust
  section below is explicit about what that means.
- Locked builds work offline from a warm cache and fail rather than
  resolving or fetching anything new.

## Trust, stated plainly

Source dependencies are trusted code. This is the most important limit in
the design, so it comes before the schemas.

Capabilities in Alien are global to a compilation. `--caps io,fs-ro`
describes what the whole program may do, not what each package in it may
do. A manifest therefore cannot sandbox a dependency inside your build,
and `alien-deps` does not claim otherwise. The tool also does not control
the `--caps` your build finally passes; `alien-deps caps` prints the union
the graph declares, but using it is your Makefile's choice.

What the tool can do is still worth having:

- Each package declares the capabilities its own modules need, and a
  consumer grants a ceiling per dependency. The default grant is `none`,
  so an effectful direct dependency always needs a line in your manifest
  that a reviewer can see. A transitive dependency's grant lives in the
  intermediate consumer's manifest instead, so the lockfile records every
  package's effective ceiling and who granted what, and reviewing the
  lockfile diff shows the whole picture.
- `alien-deps check` compiles every module of a package on its own with
  exactly its declared capabilities. This catches effectful code that a
  consumer build would miss, because the compiler shakes out unused
  functions before its capability pass. We verified that behavior
  directly: a library with an unused file-reading function passes a
  consumer build under `--caps io` and fails its isolated check under
  `--caps none`. One verified case is not a coverage proof for private,
  unreachable, macro-generated, or re-exported code, and the tests treat
  those shapes separately rather than assuming the check sees everything.

Checking is compilation, and compilation runs macros. A macro body runs
at compile time in the compiler's sandbox under `--caps none`, with the
compiler's own expansion depth, step, and memory budgets, so the macro
itself cannot read your disk. It can still burn the CPU those budgets
allow, and compiler bugs are in scope the way they are for any source you
compile. `check` adds a per-module timeout and nothing stronger.

The deeper macro limit is about output, not execution. A macro's result
is source code in your program. A macro from a package that declares no
capabilities can expand into a file read at the call site, and that read
is checked against the calling function's capabilities, not the defining
package's. If your function already holds `!fs-ro`, the expansion
compiles. The isolated check sees only a macro definition, which is pure,
so it passes. We verified this case too.

Pinning has a first-use caveat as well. The first `lock` trusts whatever
the ref points at that day; the hash then makes every later change
visible, but it cannot tell you the first tree was the one the author
meant. There are no signatures in v1, and transport security is whatever
HTTPS or SSH to that host gives you. Review the tree when you first lock
it, not just the manifest line.

So the honest summary is: declarations and isolated checks catch
accidents, drift, and undeclared effects in ordinary functions. They do
not contain a hostile dependency, and a macro-using dependency deserves
the same review as code you paste into your own tree. Pinning by commit
and hash, plus re-verifying the cache before every use, means the code
you reviewed is the code you keep building. That is the real protection
v1 offers.

### The compiler change that would close the gap

The compiler knows which library root each module came from, so a
per-root capability map is the natural starting point: accept something
like `--caps-map <file>` mapping each `--lib-dir` root, the entry
directory, and the standard library to a capability list, and check every
function against the list for its defining module in addition to the
global list.

That alone would not close the hole, because macros borrow their caller's
powers. Closing it needs expansion provenance: nodes a macro generates
would carry the macro's defining module, and capability checks on
generated code, whether effectful builtins, calls to effectful library
functions, nested macro calls, generated definitions, or foreign-function
access, would have to satisfy both the caller's capabilities and the
defining package's. Caller-supplied syntax passed into a macro keeps the
caller's provenance, which is where the careful work sits. This design
identifies the direction and its hard part. It does not claim a small
patch proves it, the change is not implemented here, and nothing in v1
depends on it.

## What a package looks like

```
alien-redact/
  alien.sexp
  LICENSE
  README.md
  lib/
    redact.aln
    redact/
      pan_luhn.aln
      secret_scan.aln
```

Module names come from paths under the library directory, matching the
compiler's existing rule: `lib/redact/pan_luhn.aln` is module
`redact.pan_luhn`, and a consumer writes `(import redact.pan_luhn :as pan)`.
Every module must sit inside the package's declared namespace, meaning it
is either the namespace itself or begins with it and a dot. Each path
component is a lowercase letter followed by lowercase letters, digits, or
underscores, so hyphens, extra dots, uppercase names, and leading digits
are errors rather than ambiguities. A package whose modules escape its
namespace is rejected, because the namespace is what makes collision
checks possible before the compiler ever runs.

Only `.aln` files under the library directory are importable, which is
what source-only means here. The pinned tree may still carry
documentation, licenses, tests, fixtures, and other files, and the hash
covers all of them, but nothing outside the library directory can be
imported and nothing anywhere in the tree gets executed by fetching.
Generated Alien source must be committed by the package author; the tool
will not generate it, since generation would mean running package code or
trusting a build step. A package may list committed generated files with
`(generated "lib/redact/tables.aln" ...)` so reviewers know which files
not to edit by hand, and the tool checks that listed files exist.

Namespaces are one component and nobody allocates them, so two unrelated
packages can pick the same one and simply cannot be used together until
one renames. A registry would solve allocation by creating a gatekeeper,
and v1 would rather have the collision be a clear error than have the
gatekeeper. The same reasoning rules out two versions of one package in a
graph: module names would need aliasing the compiler does not have.

## Manifest format

`alien.sexp` is data, never code. The parser accepts lists, symbols,
strings with `\"`, `\\`, `\n`, and `\t` escapes, non-negative integers,
and semicolon comments. Limits are part of the format: at most 256 KiB,
32 levels of nesting, and 100,000 atoms, with symbols restricted to
printable ASCII without quotes, parentheses, or semicolons. Unknown
fields, duplicate fields, and duplicate dependency names are errors
rather than things to ignore, because a package manager that guesses at a
hostile or mistyped manifest fails in the worst direction. Strictness
needs an escape hatch, and `format` is it: a manifest whose format the
tool does not know is an error telling you to upgrade the tool, and any
field addition bumps the format rather than sneaking in.

A library package:

```lisp
(alien-package
  (format 1)
  (name alien-redact)
  (namespace redact)
  (version "0.1.0")
  (license "MIT OR Apache-2.0")
  (license-files "LICENSE")
  (lib "lib")
  (caps none)
  (alien (>= "0.1.1") (< "0.2.0")))
```

A consumer, which may itself be a package:

```lisp
(alien-package
  (format 1)
  (name my-app)
  (version "0.1.0")
  (license "MIT")
  (license-files "LICENSE")
  (caps io fs-ro)
  (toolchain
    (version "0.1.1")
    (rev "0123456789abcdef0123456789abcdef01234567"))
  (deps
    (alien-redact
      (git "https://github.com/example/alien-redact.git")
      (ref "v0.1.0"))
    (local-thing
      (path "../local-thing")
      (max-caps fs-ro)))
  (overrides
    (shared
      (git "https://github.com/example/shared.git")
      (rev "89abcdef0123456789abcdef0123456789abcdef"))))
```

Required fields are `format`, `name`, `version`, `license`, and `caps`.
`lib` defaults to `"lib"`, and `namespace` is required only when the
package exposes modules, so an application or an official repository that
needs just a toolchain pin does not invent a namespace. A dependency,
though, must expose at least one module inside a declared namespace.

Field rules:

- `name` is lowercase letters, digits, and hyphens, starting with a
  letter. `namespace` is one module path component. The name in a
  dependency requirement must match the name the fetched package declares,
  so a repository cannot quietly become a different package.
- `version` is digits and dots, and it is informational in v1. It appears
  in the lockfile and in update messages, but resolution never selects
  by it.
- `license` is an SPDX expression kept as written; the tool checks its
  character set, not license law. `license-files` names files inside the
  package tree that must exist, so a `subdir` package carries its own
  license text rather than pointing outside its boundary.
- `caps` lists capability names exactly as `--caps` spells them (`io`,
  `fs-ro`, `fs-rw`, `fs`, `net`, `exec`, `actors`, `jit`, `try`, `ffi`,
  `trace`), or `none` on its own. Internally every list normalizes to a
  set of primitive capabilities, with `fs` expanding to both filesystem
  halves and `fs-rw` implying `fs-ro`, matching the compiler. Grants
  combine by set intersection, which is well defined even when two
  consumers grant incomparable sets like `io` and `fs-ro`.
- `alien` gives version constraints checked against the toolchain
  version. `toolchain` belongs to a root manifest and records the Alien
  version, and optionally the exact `alienlang/alien` commit it replaces
  `ALIEN_REV` with. The tool does not download or build a compiler in v1,
  because prebuilt release tarballs and reusable CI are separate topology
  prerequisites with their own trust story. It also cannot prove that a
  version and a revision agree, since it has no compiler release index.
  What it can do is check constraints against the declared version,
  compare a supplied compiler binary's `--version` when that binary
  reports a release, and print the pinned revision for CI with
  `alien-deps toolchain-rev`.
- A dependency has exactly one source. `(git "URL")` takes either
  `(ref "v0.1.0")` for a tag or branch you expect to update from, or
  `(rev "40-hex")` for a commit fixed in the manifest itself. Refs are
  validated as plain tag or branch names, with no `..`, colons, or leading
  dashes, and a tag wins over a branch of the same name, with annotated
  tags peeled to their commit. Revisions are 40 hex characters; SHA-256
  Git repositories are not supported in v1. `(subdir "pkg")` names a
  package inside a larger repository, and the package tree is exactly
  that subdirectory. `(max-caps ...)` grants a capability ceiling and
  defaults to `none`.
- Paths inside a package, meaning `lib`, `subdir`, `license-files`, and
  `generated`, must stay inside it: relative, no `..` or `.` components,
  no absolute or drive-qualified forms. Containment is checked on the
  written path and again on the materialized tree, where symlinks are
  already forbidden.
- Local sources belong to the root alone. `(path "../x")` is relative to
  the root manifest directory, and `file://` Git URLs are likewise
  root-only. A transitive dependency cannot name a directory on your
  disk, because its relative paths would have no honest anchor and enough
  `..` components can walk anywhere. If you need a local copy of something
  transitive, a root override says so explicitly.
- `(overrides ...)` at the root replaces the source of every requirement
  for that name in the graph. An override changes where a package comes
  from, never what it's allowed to declare: edge grants still apply, and
  the lockfile marks the package as overridden. Overrides exist so a
  diamond conflict has an explicit, reviewable answer instead of a clever
  one. An override for a package that is not in the graph is an error,
  since it's almost certainly a leftover.
- A dependency's own `toolchain` and `overrides` are ignored while it's a
  dependency. The same repository has to work as a root when its authors
  build it and as a dependency when you do, and your root manifest is the
  one that governs your graph.

Git URLs are allowlisted by scheme: `https://`, `ssh://`, and root-only
`file://`. Anything else is rejected, including Git's `ext::` and `fd::`
transports, which would turn a manifest into command execution, URLs that
begin with a dash, which could be read as options, and embedded
credentials in HTTPS userinfo, which would put tokens into manifests and
lockfiles. The tool also passes `--end-of-options`, restricts Git's own
protocol list, and runs Git with a scrubbed environment and configuration:
inherited `GIT_*` variables are dropped, system and global config are
ignored unless you opt back in for private repositories, and hooks,
fsmonitor, and credential prompts stay off. URL rewriting and proxy or SSH
commands from somebody's global config therefore cannot redirect a fetch
by default. Transitive HTTPS and SSH sources can still name hosts inside
your network, which is worth remembering before the first lock of a graph
you have not read; after that, locked fetching uses only the sources the
lockfile records.

## Lockfile format

`alien.lock` is generated, committed, and byte-stable. The same graph
always produces the same bytes: packages sorted by name, fields in a
fixed order, no timestamps, no absolute paths, no cache locations, LF
endings, and one quoting rule for strings.

```lisp
;; Generated by alien-deps. Do not edit; run "alien-deps lock" or "alien-deps update".
(alien-lock
  (format 1)
  (root (name my-app) (namespace my_app) (lib "lib") (caps io fs-ro))
  (toolchain (version "0.1.1") (rev "0123456789abcdef0123456789abcdef01234567"))
  (package
    (name alien-redact)
    (version "0.1.0")
    (namespace redact)
    (lib "lib")
    (license "MIT OR Apache-2.0")
    (source (git "https://github.com/example/alien-redact.git") (ref "v0.1.0"))
    (commit "89abcdef0123456789abcdef0123456789abcdef")
    (sha256 "...64 hex...")
    (caps none)
    (ceiling none)
    (grants (my-app none))
    (deps)))
```

The lockfile records the root's own namespace, library, and capabilities,
each package's declared and effective capabilities with grant provenance,
whether a package arrived by override, and the dependency edges. Locked
commands check the manifest against it in a defined order: the root
fields and toolchain first, then every direct requirement and override
source, then reachability, meaning every locked package must be reachable
from the root through recorded edges and nothing reachable may be missing.
Any disagreement is an error telling you to run `lock`; locked commands
never repair the lockfile.

The content hash covers the whole package tree, not just the library
directory, so a changed license or a swapped fixture is as visible as a
changed module. The exact input is the ASCII string `alien-deps-tree-v1`
plus a line feed, then one record per file sorted by path bytes: the
relative path, a NUL, the mode as ASCII `100644` or `100755`, a NUL, the
size in decimal, a NUL, the file's SHA-256 in lowercase hex, and a line
feed. Empty directories carry no files and so do not appear, which also
means they do not materialize. Git's own object IDs are SHA-1 in most
repositories; the content hash is the pin that does not depend on that.

Path dependencies hash the bytes on disk, excluding `.git/` and
`.alien-deps/` at the package root, with the mode taken from the
executable bit. That can differ from the same tree fetched through Git,
where line-ending conversion in a working copy never reaches the blobs.
The difference is real, so switching a dependency from path to Git is a
lockfile change you review, not a coincidence you rely on.

## Resolution and updates

Resolution walks requirements starting from the root, visiting each
manifest's dependencies in name order so errors and reports don't depend
on declaration order. Each name resolves once. A second requirement for
the same name must be identical as written, same source string, same ref
or rev, same subdir, because v1 does no URL normalization and pretending
two spellings are one repository is how surprises start. Otherwise
resolution stops and prints both requirement chains, for example
`my-app -> a -> shared` against `my-app -> b -> shared`, with the two
sources and the override line that would settle it. Cycles, a package
depending on itself, and a dependency on the root's name are all errors
that name the chain.

There is no version backtracking because there is nothing to backtrack
over: no registry lists versions, and a Git ref names one commit. Adding
a solver would force a registry or a tag-scanning convention, and either
one would be a bigger, more permanent decision than v1 should make on
speculation. If real graphs turn out to need ranges, the lockfile already
records everything a solver would have to produce.

`alien-deps lock` keeps existing Git pins where the manifest still asks
for the same source and ref, resolves what is new, drops what left the
graph, and always rehashes path dependencies, since they're local, cheap,
and probably being edited on purpose. `alien-deps update` re-resolves
refs, for one package or all of them. Either way the report covers the
whole graph difference, not just moved refs: packages added or removed,
and for each changed package the old and new version, commit,
capabilities, license, namespace, and source. A capability increase is
called out separately and still has to fit every consumer's grant, so an
update cannot widen what a dependency may declare without a manifest
edit. Commits pinned with `(rev ...)` never move during an update;
changing one is a manifest edit by definition.

Test-only dependencies are deliberately absent from v1. A package's tests
can use a root manifest of their own, and consumers never inherit test
dependencies they did not ask for. If that turns out to hurt in practice,
a `dev-deps` field is a format bump with evidence behind it.

## Fetching, the cache, and hostile trees

The cache defaults to `.alien-deps/cache` inside the project, with
`--cache` or `ALIEN_DEPS_CACHE` to move it, for example to a shared CI
cache. Project-local by default keeps one project's cache from poisoning
another's. Deleting a cache is usually safe, with one honest exception:
it may hold the only copy you have of a commit the remote no longer
serves.

```
.alien-deps/cache/v1/
  git/<sha256-of-url>.git/     bare mirror, fetch target only
  src/<content-sha256>/
    index.sexp                 path, mode, size, and hash per file
    tree/                      materialized package source, read-only
  tmp/                         staging, same filesystem as src/
```

Cache paths the tool creates must not be symlinks, and it checks the
components it manages before writing through them, which matters most for
a shared cache. Bare mirrors get their configuration from the tool on
every use rather than being trusted as found, so a planted mirror config
cannot add hooks or rewrites to a later fetch.

Fetching a Git dependency never checks out a working tree. The tool
fetches into the bare mirror, asking first for the exact commit at depth
one when it needs a locked or revision-pinned commit, since that bounds
how much history a dependency can make you download. Servers that refuse
unadvertised commits get a fallback fetch of branches and tags, and the
design does not pretend that path is size-bounded; a fetch timeout and
the tree limits below are what v1 has. Ref resolution reads
`git ls-remote` for the one tag or branch asked for. The tool then reads
the commit's tree with `git ls-tree`, validates every entry and the blob
sizes, and only then reads blobs with `git cat-file`. That path runs no
hooks, applies no smudge or clean filters, expands no export
substitutions, and follows no submodules or large-file pointers. A path
dependency goes through the same validation by walking the directory with
`lstat`, never following links.

Validation rejects, with the offending path in the message:

- Symlinks and submodules anywhere in the package tree, and for path
  dependencies every special file: FIFOs, sockets, and devices. A source
  package does not need any of them, and several are classic ways out of a
  directory.
- Paths that are not printable ASCII, plus absolute paths, `..` or `.`
  components, empty components, backslashes, colons, control characters,
  trailing dots or spaces in a component, Windows reserved names, and
  paths over 240 bytes or components over 100. ASCII-only paths are a real
  restriction, and v1 takes it knowingly: case folding and Unicode
  normalization differ across filesystems, and portable source should not
  depend on them.
- Paths that collide after ASCII case folding, since a tree that is fine
  on Linux and ambiguous on a default macOS filesystem is not portable
  source. The same check covers module names across packages.
- Trees over the format's limits, which are 10,000 files, 64 MiB per
  file, and 256 MiB in total. The limits live in the format rather than in
  somebody's configuration, because changing them quietly could make an
  existing lockfile unusable on another machine.

Materialized files are written read-only with a fixed mode regardless of
the Git mode. Executable bits stay in the hash and the index, where they
are information, instead of on disk, where they would be an invitation.

Publishing into the cache is atomic in visibility. The tool stages a
complete package in a uniquely named directory under `tmp/`, verifies its
hash, then renames it into `src/` on the same filesystem. If the rename
finds an entry already there, from a concurrent run or an earlier one, the
tool verifies that entry instead of replacing it, since entries are keyed
by content hash and two runs cannot honestly disagree about what belongs
at a path. A crash leaves either nothing or the crashed run's staging
directory, which later runs ignore; the tool removes only staging it
created itself, never another run's. None of this promises power-loss
durability, and it does not need to, because verification catches a torn
entry before anyone builds with it.

Verification runs before every use, in `fetch`, `lib-dirs`, `check`, and
`verify` itself. It recomputes each file's hash, rejects files the index
does not list or lists but the tree lacks, and recomputes the package
hash to compare against the lockfile, so a tampered index that agrees
with a tampered tree still fails. Read-only files inside a project are
not immutable, which is exactly why the check runs each time instead of
once at fetch. The remaining gap is time-of-check to time-of-use: somebody
who can rewrite your cache between verification and compilation can still
change what compiles, and no user-space cache layout fixes that.

## Commands

Every command takes `--project DIR` (default the current directory),
`--cache DIR`, `--offline`, `--stdlib DIR`, and `--alien PATH` where a
compiler matters. Locked commands are simply what `fetch`, `verify`,
`check`, and `lib-dirs` are: they require `alien.lock`, they never edit
it, and `--locked` is accepted as the explicit spelling for scripts that
want to say it out loud.

- `alien-deps lock` resolves the manifest, materializes what it resolved,
  and writes `alien.lock` atomically.
- `alien-deps update [name]` re-resolves refs and reports the whole graph
  difference.
- `alien-deps fetch` materializes exactly what the lockfile says. A cache
  hit wins for a path dependency; on a miss the tool reads the directory
  and requires the locked hash, so local edits under a locked build are an
  error rather than a silent change. Run `lock` when you meant the edit.
- `alien-deps verify` checks the cache against the lockfile, including
  hashes, namespaces, module collisions, and Alien version constraints.
- `alien-deps check` runs the isolated capability check for the root and
  each package. Each module file is copied alone into an empty temporary
  directory and compiled there with `--check-only` and exactly its
  package's declared capabilities, with the standard library, its own
  package, and its dependencies as library roots. Copying it out matters:
  the compiler searches the entry file's directory first, so compiling a
  module in place would let siblings shadow imports in ways the real build
  never sees. Imported dependency code is present, so a package that calls
  an effectful dependency function must declare those effects itself,
  which is the behavior you want.
- `alien-deps lib-dirs` prints the `--lib-dir` flags for a build, one
  `--lib-dir PATH` per line by default, or one shell-quoted line with
  `--shell`. With `--entry FILE` it also checks that nothing beside the
  entry file shadows a package namespace, since the entry directory wins
  over every library root and namespace uniqueness alone cannot see that.
- `alien-deps caps` prints the union of capabilities the graph declares,
  in `--caps` spelling.
- `alien-deps toolchain-rev` prints the pinned Alien revision for CI.

`--offline` forbids the network outright. Path dependencies, a warm cache,
and commits already in a bare mirror still work, since none of them need
it. A locked package that cannot be materialized from those is an error
that names the package and the hash it wanted, not a reason to fetch.

Library ordering is deterministic: the standard library first, then the
root package, then dependencies sorted by name. The tool finds the
standard library beside the compiler binary by default, or takes
`--stdlib`, and when it has one it rejects namespaces that reuse a
standard library top-level name. When it cannot find one, it says the
standard library collision check was skipped rather than implying it ran.
The compiler takes the first match from left to right after the entry
directory, so order would matter if collisions were allowed. Between the
namespace, standard library, and entry checks they are not, which makes
the order a reproducibility guarantee rather than a semantic choice.

## Errors people will actually hit

Every failure names the package, what was expected, what was found, and
the next action where one exists. The cases the design treats as
first-class:

- Conflict: two requirements for one name, with both chains and the
  override that settles it.
- Missing package: a path that does not exist, a repository that cannot
  be fetched, or a ref that does not resolve, kept distinct from each
  other because the fixes differ.
- Vanished or rewritten history: a locked commit that neither the mirror
  nor the remote will serve. That can mean a force push, a deleted tag
  whose commit became unreachable, or a server that refuses unadvertised
  commits, and the error lists those possibilities instead of accusing
  anyone. A ref that simply moved is not an error at all in locked mode,
  since locked fetching uses the recorded commit and never consults the
  ref; `update` is where the move shows up, with old and new commits.
- Corruption: a cache entry whose files do not match its index or the
  lockfile hash, or a path dependency that drifted under a locked build.
  Locked and offline runs stop; an unlocked `lock` may replace a cache
  entry after saying so.
- Yanked releases do not exist without a registry. Deleting a tag does
  not break anyone whose cache holds the tree or whose remote still serves
  the commit, and when the commit is truly unservable the error is the
  vanished-history one above. Authors who need a release gone should say
  so loudly and publish a fixed one, because the tool cannot unpublish
  source people already pinned.
- Capability and version mismatches, namespace collisions, and hostile
  tree entries, each with the field or path responsible.

## Reproducibility

Given the same manifest, lockfile, toolchain, and cache location, the tool
produces the same `--lib-dir` ordering and the same source bytes on any
machine. A moved cache changes the literal paths, of course, and a path
dependency needs either the sibling directory or a warm cache. Nothing in
the lockfile or the cache index carries a timestamp, a hostname, a
username, or an absolute path. Path dependencies record the path as
written in the manifest, which is relative, plus the content hash that
actually pins them. File modes on disk are fixed, ordering is sorted by
bytes rather than locale, and the hash input is defined exactly so an
independent implementation can reproduce it.

## Migrating an official side repository

Take `alien-harness` as the shape: `ALIEN_REV` holds a 40-hex commit, the
Makefile takes `ALIEN_DIR`, and CI checks Alien out at the pin. Migration
is deliberately boring and reversible:

1. Add `alien.sexp` with the repository's name, license, declared
   capabilities, and a `toolchain` entry carrying the same commit
   `ALIEN_REV` already holds. Nothing else changes, and CI can assert the
   two pins agree while both exist.
2. Run `alien-deps lock` and commit `alien.lock`. With no dependencies
   this only records the toolchain pin in structured form.
3. Point CI at `alien-deps toolchain-rev` instead of `ALIEN_REV`, then
   delete `ALIEN_REV` in a separate change once the new path has run green.
4. Add real dependencies one at a time, each with an explicit capability
   grant when it needs effects.

A repository that exposes modules outside one namespace has to move them
before anyone can depend on it, though it can carry a toolchain pin and
its own dependencies first. The checker will say exactly which modules
are in the way. That may be the real cost for some side repositories, and
it is better to learn it from a checker than from a collision in
someone's build. The v1 work proves this path on one official side
repository or, if moving one is not safe yet, on a fixture faithful enough
that the difference is stated plainly.

## What v1 leaves out

No central registry, no version ranges or solver, no binary packages, no
install or build scripts, no compiler downloading, no `.als` or C-ABI
library packages, no test-only dependencies, no publishing command, and
no signatures beyond what Git transport already gives you. Signing
deserves its own design; the content hash in a committed lockfile is the
anchor a signature would later attest to. Each omission is a decision to
revisit with evidence from real packages, starting with the community
pilot this design was written to invite.
