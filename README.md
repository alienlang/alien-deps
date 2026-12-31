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
build. The check misses a private unreachable function, too, since the
compiler shakes it out even in isolation. Review a dependency the way
you would review code you were about to paste into your own tree. The design document explains the exact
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

## Quick start

This walkthrough builds the tool, makes a tiny local package, locks a
consumer against it, and compiles that consumer. We ran every command in
it against a throwaway fixture on x86-64 Linux with the Alien v0.1.1
toolchain, so it should work as written. Run the commands in one shell,
because later steps use the `PATH` and `ALIEN_BIN` that earlier steps set.

You'll need a checkout of this repository with a built Alien toolchain
beside it as `../alien`, either a checkout with binaries in `build/` or a
release toolchain with binaries in `bin/`, plus `lib/` in both cases. That
directory should be real rather than a symlink, since `alien-run` refuses
a symlinked library path. There's no release binary of alien-deps yet, and
the tool itself wants `make` to build, Git for Git dependencies, and GNU
`timeout` from coreutils. A missing `timeout` stops a fetch or a check
rather than letting a hostile remote or macro run without a bound.

From the alien-deps checkout, compile and install the native binary:

```sh
make ALIEN_DIR=../alien PREFIX="$HOME/.local" install
export PATH="$HOME/.local/bin:$PATH"
alien-deps version
```

`alien-run --build-only` does the compiling, and the Makefile gives it a
private temporary cache, because `--build-only` won't combine with
`--no-cache` and an install shouldn't depend on whatever an earlier run
cached. The result is a standalone native binary under
`$(DESTDIR)$(PREFIX)/bin`, with `BINDIR` available when your layout needs
it. It needs neither this source tree nor the Alien library to run; we
checked that by locking a project with the installed binary alone in an
empty directory and an empty environment. The `check` command still needs
an Alien compiler, of course, and so does building your own program.

Move up beside the two checkouts, note where the compiler lives, and make
the package and the consumer:

```sh
cd ..
if [ -x alien/build/alien ]; then
  ALIEN_BIN="$PWD/alien/build/alien"
else
  ALIEN_BIN="$PWD/alien/bin/alien"
fi
export ALIEN_BIN

mkdir -p greet-lib/lib my-app/app

cat > greet-lib/alien.sexp <<'EOF'
(alien-package
  (format 1)
  (name greet-lib)
  (namespace greet)
  (version "0.1.0")
  (license "MIT")
  (license-files "LICENSE")
  (lib "lib")
  (caps none))
EOF

cat > greet-lib/lib/greet.aln <<'EOF'
;;; lib/greet.aln -- One pure greeting function.
(module greet
  (export greeting)

  ;; Returns a greeting for who.
  (def greeting ((who str)) -> str (cat "hello, " who)))
EOF

cp alien-deps/LICENSE greet-lib/LICENSE
```

The package declares `(caps none)`, so the consumer doesn't have to grant
it anything. That's the default grant working as intended: an effectful
dependency needs an explicit `(max-caps ...)` line in your manifest, where
a reviewer can see it. Now the consumer, whose manifest is deliberately
minimal for now:

```sh
cat > my-app/alien.sexp <<'EOF'
(alien-package
  (format 1)
  (name my-app)
  (version "0.1.0")
  (license "MIT")
  (license-files "LICENSE")
  (caps io)
  (deps
    (greet-lib
      (path "../greet-lib"))))
EOF

cat > my-app/app/main.aln <<'EOF'
;;; app/main.aln -- A consumer of greet-lib.
(import greet :as greet)

;; Prints the dependency's greeting.
(def xa-cli-main () -> i64 !io
  (print (greet/greeting "Alien"))
  0)
EOF

cp alien-deps/LICENSE my-app/LICENSE
```

Lock the graph, check the package under its declared capabilities, and ask
for the library roots a build needs:

```sh
cd my-app
alien-deps lock --alien "$ALIEN_BIN"
alien-deps check --alien "$ALIEN_BIN"
alien-deps lib-dirs --alien "$ALIEN_BIN" --entry app/main.aln
```

Locking prints `added greet-lib 0.1.0@<hash>` and
`locked 1 package in alien.lock`,
writes `alien.lock`, and materializes the verified package under
`.alien-deps/cache`. No dependency code runs during that step. The check
is different, as the trust paragraph above explains, because it compiles
each module and therefore runs its macros in the compiler sandbox. The
library roots come back with the standard library first and the cached
package after it, re-verified before the tool prints a path.

Compiling the consumer takes the shell-quoted form of those roots. A plain
substitution wouldn't honor the quoting, so the commands below load the
quoted line into the shell's arguments first, and a path with a space or a
quote in it still survives:

```sh
LIB_DIRS=$(alien-deps lib-dirs --shell --alien "$ALIEN_BIN" --entry app/main.aln)
eval "set -- $LIB_DIRS"
"$ALIEN_BIN" --check-only --caps io "$@" --file app/main.aln
"$(dirname "$ALIEN_BIN")/alien-run" "$@" app/main.aln
```

The compile reports no errors, and the program prints `hello, Alien`. For
a build you'd actually keep, put the `--shell` line in your Makefile,
where the recipe shell parses the quoting as it stands, and commit
`alien.sexp` and `alien.lock` together.

A Git dependency keeps the same shape, with a URL and a ref where the path
sat. This repository doesn't exist, but the form parses and validates, and
we exercised the fetching behind it against a local Git fixture:

```lisp
(greet-lib
  (git "https://github.com/example/greet-lib.git")
  (ref "v0.1.0"))
```

The first lock of that graph is still trust on first use. The commit and
the content hash make every later change visible, but only reading the
tree tells you whether the first one deserved your trust, and using a
dependency at all means compiling its source, macros included, into your
program. Before CI, add a `(toolchain (version "...") (rev "<40-hex>"))`
pin to the root manifest and lock again. [docs/ci.md](docs/ci.md) explains
the reusable workflow from there, including the parts that haven't run on
GitHub yet.

## Development

This repository follows the Alien repository template. Check out
`alienlang/alien` at the commit in `ALIEN_REV`, build its toolchain, then:

```sh
make ALIEN_DIR=../alien install-hooks
make ALIEN_DIR=../alien check
make ALIEN_DIR=../alien test
```

The tool itself is Pure Alien, with Git as its only external fetch
dependency. It also calls `/usr/bin/env`, `timeout`, and `rmdir` around
Git, because the language has no exec-with-environment or
directory-removal builtin and a fetch shouldn't be able to hang forever.
The design describes each of those calls.

## License

MIT. See [LICENSE](LICENSE).
