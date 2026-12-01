# werb

`werb` is the enhanced version of `brew` :)

It's a hardened, dependency-free, Homebrew-compatible package manager written in
Rust - yes, Rust is sexy.

I love Ruby, but `brew` serializes everything behind a global lock: you cannot
remove a package while another one is still being installed. Homebrew already
downloads in parallel; `werb` makes the _whole_ operation concurrent and adds
the things I always missed - atomic upgrades, rollback and a real lockfile.

> **Status:** greenfield. The commands below describe the intended CLI surface.

## Why werb?

- **Zero External Dependencies:** The JSON parser, SHA-256, tar reader, gzip
  decoder, Mach-O/ELF path patcher, dependency resolver and lock manager are all
  written from scratch using only the Rust standard library. HTTPS is delegated
  to the system `curl` in an isolated subprocess; `werb` never implements TLS
  itself and links no crates.
- **Offline-First:** Only one module talks to the network. Everything else works
  from the local store, so `werb install --offline` installs from cached
  metadata and bottles, and the full test suite runs against an in-repo mock of
  Homebrew's API and bottle server with no internet required.
- **Truly Concurrent:** Resolve, download, extract, link and remove all run in
  parallel. Locks are per package, not global, so `werb uninstall foo` works
  while `werb install bar` is still running.
- **Atomic by Design:** Every change creates a new _generation_ and switches to
  it with a single atomic symlink swap. A crash or failed upgrade never leaves a
  half-installed tree, and `werb rollback` is instant.
- **Hardened by Default:** Every download, tarball and metadata payload is
  treated as hostile. The install path is continuously tested against injected
  faults (killed processes, corrupted store blobs, truncated downloads,
  malicious archives, lock contention).
- **Strict Secret Hygiene:** Guarantees that API and registry tokens never leak
  into process arguments, persistent files, or log output.
- **Deterministic:** The same metadata snapshot and request always produce the
  same install plan, `werb.lock` is written canonically, and a generation can be
  rebuilt byte for byte from the lockfile.
- **Never Runs Formula Code:** Formulae are Ruby, and `werb` does not evaluate
  them. It installs Homebrew's prebuilt bottles using their JSON metadata only.

## Core Components

1. **Metadata Compiler:** An in-repo JSON parser that reads Homebrew's formula
   metadata, validates it against a strict schema, rejects oversized or
   malformed payloads, detects dependency cycles, and outputs a deterministic,
   typed install plan.
2. **Fetcher:** The only component with network access. Drives the system `curl`
   as a subprocess for the JSON API and bottle downloads, supports resumable
   downloads, and hands every file to the store for verification before anything
   else can read it.
3. **Content-Addressed Store:** Keeps bottles under their sha256. A blob is
   written to a temporary file, verified, then atomically renamed into place; a
   digest mismatch is rejected, never extracted. Identical bottles are stored
   once.
4. **Safe Extractor & Relocator:** An in-repo tar reader and gzip decoder that
   refuse path traversal (`../`), absolute paths, symlinks escaping the prefix,
   oversized entries, and decompression bombs. Rewrites the Homebrew prefix
   embedded in Mach-O and ELF binaries and text files so bottles run from
   `~/.werb`.
5. **Generation Manager & Lock Manager:** Builds each generation as a tree of
   symlinks into the store and activates it with an atomic rename. Per-package
   file locks let independent operations run concurrently; locks held by dead
   processes are detected and recovered.
6. **Secret & Auth Subsystem:** Handles `HOMEBREW_GITHUB_API_TOKEN` and the
   short-lived bearer tokens ghcr.io requires for bottles. Tokens reach `curl`
   through a `0600` config file or stdin, never `argv`; temporary files are
   removed on exit (including on panic), and all output is redacted.
7. **Fault Injector & Harness:** A property-based testing suite that kills
   `werb` mid-install and mid-upgrade, corrupts and truncates store blobs, feeds
   malicious tarballs and malformed JSON from the mock server, and runs many
   `werb` processes against the same packages to prove that no generation is
   ever left broken and no lock ever deadlocks.
8. **CLI & Audit Layer:** A minimal argument parser and a deterministic,
   redacted audit log that records every generation change (what was installed,
   removed or upgraded, with hashes and outcome). `werb generations` and
   `werb rollback` are built on this log.

## Layout

```
~/.werb/
├── store/               # content-addressed bottles: <sha256>/
├── generations/         # 1/, 2/, 3/ ... each one a tree of symlinks into store/
├── current -> generations/3
├── bin -> current/bin   # the only directory you add to PATH
├── locks/               # per-package lock files
└── audit.log            # redacted record of every change
```

## Install

```bash
cargo install --git https://github.com/ruyrocha/werb
werb init                        # creates ~/.werb and prints the PATH line to add
```

`werb` requires `curl`, which ships with macOS and most Linux distributions.

## Usage

Install, remove and upgrade packages:

```bash
werb install ripgrep jq fd       # all three in parallel
werb uninstall wget              # can run while another install is in progress
werb upgrade                     # upgrades everything into a new generation
werb upgrade --dry-run           # shows the plan without changing anything
werb install --offline jq        # installs from the local store only
```

Undo a bad upgrade:

```bash
werb generations                 # lists generations and what changed in each
werb rollback                    # switches back to the previous generation
werb rollback --to 12
```

Reproduce an environment on another machine:

```bash
werb lock                        # writes werb.lock with exact versions and hashes
werb sync                        # installs exactly what werb.lock says
```

Search and inspect:

```bash
werb search postgres
werb info postgresql@17 --json
werb audit show --last
```

Run the fault-injection conformance suite:

```bash
cargo run -- test fault-harness
```

Every command supports `--json` and returns stable exit codes.

## Vision

The client is only the first stage. The long-term goal is a hermetic,
reproducible package build system for Homebrew-style formulae, where every
package can be built from source and verified bit for bit. Each stage is useful
on its own and lays the groundwork for the next one.

1. **The client.** Everything described above: concurrent, atomic,
   lockfile-based, and never runs formula Ruby code.
2. **Formula translator.** A static translator, in Rust with no crates, that
   parses Homebrew-style Ruby formulae (without evaluating them) and converts
   them into a declarative build spec made only of structured actions - no raw
   shell. It targets the regular patterns first (autotools, CMake, Meson, Cargo,
   Go, Python). Formulae with logic it cannot translate faithfully are rejected,
   not approximated. Coverage is reported per pattern.
3. **Hermetic, reproducible builds.** A build engine that compiles packages from
   their specs with no network access, a pinned toolchain, and fixed timestamps
   (`SOURCE_DATE_EPOCH`), isolated with Linux namespaces (mount, network, user).
   Reproducibility is reported per package as a level, not a yes/no: _built
   hermetically_, _reproducible modulo prefix_, or _bit-for-bit_. Packages with
   non-determinism the build can't remove are excluded from the bit-for-bit
   set - never counted.
4. **Verifiable binary cache.** Build outputs are stored by their hash, and any
   package can be rebuilt independently and compared against the cached one. A
   mismatch is reported, never served.

Fault injection and hostile-input testing are a requirement for every stage from
its first commit, not something added once it works: a translator fed malformed
Ruby, a build that tries to escape its sandbox, and a cache entry with a
mismatched hash must all be rejected.

## Scope, Sources & Licences

werb is developed in an offline workspace, so every input the project uses is
local and its licence is known:

- **Generated formulae (primary corpus).** An in-repo generator produces
  Homebrew-style Ruby formulae covering each supported build pattern, plus
  deliberately hostile and malformed variants for the fault harness. They are
  original to this project and licensed Apache-2.0 like the rest of werb.
- **Local source archives.** Every formula points at a source tarball checked
  into the repo (or generated by it) under `corpus/sources/`, pinned by sha256.
  These are small programs written for this project (Apache-2.0); no third-party
  source is downloaded at build time.
- **Mock API and bottle server.** The client is tested against an in-repo mock
  of Homebrew's JSON API serving bottles built from the corpus above.
- **Real homebrew-core formulae (optional).** Homebrew's formulae are
  BSD-2-Clause. A pinned snapshot may be vendored later under
  `corpus/homebrew-core/` with its licence and attribution kept intact; it is
  not required for any stage. Each upstream package keeps its own licence
  (recorded as SPDX in its formula), and its source is only vendored when that
  licence permits redistribution.

**Out of scope:** macOS sandboxing, Homebrew attestation verification, and casks
are also out of scope for now.

The headline metric is **the share of the formula corpus that werb can
translate, build, and reproduce bit for bit** - always published with its
breakdown (translated, built hermetically, reproducible, bit-for-bit, excluded),
because the distribution says more than the single number.

## Using werb alongside brew

`werb` keeps its own prefix and never touches Homebrew's, so both can be
installed at the same time. Use `brew` for anything `werb` can't do yet.

## Limitations

- **No building from source.** Formulae are Ruby code, which `werb` does not
  run. A formula without a bottle for your platform can't be installed.
- **No third-party taps (yet).** Only taps that publish JSON metadata and
  bottles can be supported.
- **Relocation:** some bottles built for Homebrew's default prefix may not
  survive path rewriting into `~/.werb`; `werb` refuses to activate them rather
  than install something broken.
- **Casks:** planned, not in the first release.

## Development & AI Review

This project is built with an emphasis on strict review of AI-generated code.
AI-written code is not executed until it passes:

1. **Static analysis:** The in-repo linter (and `cargo clippy` if permitted in
   the environment).
2. **Unit gates:** Targeted tests for the modified component.
3. **Manual review:** A strict checklist applied to the hardened paths (archive
   extraction, path relocation, lock handling, token handling, and
   fault-injection hooks).

Only after these gates pass does the fault harness run the new code against the
mock API and a scratch prefix.

## Related projects

Other people are taking a similar approach:
[zerobrew](https://github.com/lucasgelfond/zerobrew) and
[sps](https://github.com/alexykn/sps) (Rust), and nanobrew (Zig).

## License

Apache-2.0. See [LICENSE](LICENSE).
