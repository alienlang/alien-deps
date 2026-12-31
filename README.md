# alien-deps

`alien-deps` is an experimental source package manager for Alien. One
manifest format, `alien.sexp`, covers official side repositories and
community libraries alike, and `alien.lock` pins Git dependencies by
exact commit and content hash, and path dependencies by content hash,
so builds stay reproducible and work offline.

Read [docs/design.md](docs/design.md) first. It is the v1 design, it is
honest about what the tool cannot do, and the format may still change
before a first release.

## Trust, in one paragraph

Source dependencies are trusted code. Locking and fetching never run
install scripts or any dependency code, and the tool pins and
re-verifies every byte before a build uses it. The first lock is still
trust on first use, since v1 has no signatures, and the capability
`check` command does compile dependency source, macros included.
Alien capabilities are global to a compilation today, and a
dependency's macros expand into your program at compile time, so
per-package capability declarations and isolated checks catch accidents
and drift rather than sandboxing a hostile dependency inside the final
build. Review a dependency the way you would review code you were about
to paste into your own tree. The design document explains the exact
limits and the compiler change that would close the gap later.

## What v1 does

- Local path dependencies, and Git dependencies pinned by exact commit
  plus a SHA-256 hash of the whole package tree.
- One resolved version of each package name, with clear conflict errors
  and explicit root overrides instead of version backtracking.
- Namespaced modules with collision checks across the graph, against
  the standard library when the tool can find it, and against the entry
  file's directory when you name one.
- Source-only packages with explicit capabilities and Alien version
  constraints.
- A content-addressed cache, atomic publishing, deterministic
  `--lib-dir` ordering, and locked builds that work offline.

There is no central registry. A community package lives in a repository
its author controls, keeps its own authorship and release pace, and needs
nobody's permission to exist.

## Development

This repository follows the Alien repository template. Check out
`alienlang/alien` at the commit in `ALIEN_REV`, build its toolchain, then:

```sh
make ALIEN_DIR=../alien install-hooks
make ALIEN_DIR=../alien check
make ALIEN_DIR=../alien test
```

The tool itself is Pure Alien, with Git as its only external fetch
dependency.

## License

MIT. See [LICENSE](LICENSE).
