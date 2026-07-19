# 19. Building, Running, and Testing

The fastest way to misunderstand Neon is to read every service in isolation. The second fastest is to start all of them by hand before learning which generated identities, ports, keys, and connection strings must agree. The repository includes a small orchestrator precisely so that a developer can bring up a coherent miniature system, change one assumption, and watch the result.

That tool is `neon_local`, invoked as `cargo neon`. It is a development and integration-test control plane. It starts ordinary local processes, writes configuration beneath `.neon`, and supplies the compute-notification glue needed by the storage controller. It is not the hosted Neon control plane and is not a production deployment manager. Chapter 20 treats self-hosting separately; this chapter builds a laboratory.

## Know what the build produces

Neon is three source trees joined at protocol boundaries. Most services are Rust crates in the workspace declared by [`Cargo.toml`](../Cargo.toml). PostgreSQL and the Neon storage extension are C code built by Make, with supported PostgreSQL versions listed in the top-level [`Makefile`](../Makefile). Integration tests and orchestration fixtures are Python under [`test_runner`](../test_runner).

The default build compiles the Rust services, patched PostgreSQL distributions, the Neon PostgreSQL extensions, and the WAL proposer library. Debug builds preserve assertions and are convenient for development but are intentionally slow. A release build is much more representative for performance experiments. Do not draw throughput conclusions from the default debug pageserver.

At the time of this checkout the Makefile builds PostgreSQL 14 through 17. That is a property of this revision, not a timeless compatibility promise. The Rust version is pinned by [`rust-toolchain.toml`](../rust-toolchain.toml); let `rustup` honor it instead of silently compiling with an older system compiler.

The PostgreSQL output is a Neon-maintained downstream distribution, not a copy of the operating system's public server package. [`postgres.mk`](../postgres.mk) configures each `vendor/postgres-v*` submodule, adds the exact Git revision to PostgreSQL's version string, and installs the result below `pg_install/v*`. The `neon-pg-ext-v*` targets then invoke PGXS through that installation's own `pg_config`, compiling `neon.so` and the companion modules against the matching server headers and ABI. Packaging those files into a compute image does not change their origin: the image contains an upstream-derived but patched PostgreSQL server plus separately built Neon integration libraries.

That pairing is intentional. A system `psql` client is normally fine because the public wire protocol remains PostgreSQL's. A system `postgres` server is not a substitute for the compute binary: it lacks the core hooks, bootstrap behavior, and WAL changes described in Chapter 5. Likewise, copying a `neon.so` built for another PostgreSQL major into a public installation is neither a supported conversion nor an ABI-safe experiment. In the version 15 through 17 forks in this checkout, `FMGR_ABI_EXTRA` is explicitly branded `Neon Postgres`, allowing the module loader to distinguish a stock-built native module from one built for the Neon ABI. The constant does not identify an exact Neon revision or detect every mismatch between two Neon builds. Build the fork and its modules from the same pinned checkout, and treat them as one release artifact even though their source lives in separate directories.

This does not discard PostgreSQL's extension ecosystem. The compute-image build fetches many public extensions from their upstream projects, applies a small number of project-specific patches where needed, and compiles the native modules against the Neon distribution's `pg_config`. Pure SQL extensions and source-compatible C or Rust extensions can remain familiar, but a precompiled `.so` from an arbitrary PGDG or operating-system package is not promised to load. Compatibility at the SQL and extension-source level is broader than compatibility at the server-module ABI, WAL, or `PGDATA` level.

At runtime, the control plane must include `shared_preload_libraries = 'neon'` in the compute specification, either in the supplied `postgresql_conf` text or structured settings, and `compute_ctl` renders that configuration for the matching `postgres` binary. Loading the library at postmaster startup installs the remote-storage and WAL-proposer machinery; a later `CREATE EXTENSION neon` operation creates or upgrades SQL-visible objects only in the database where the command runs. This two-stage loading model is why an installed extension control file alone is not evidence that a process is a valid Neon compute—and why a self-hosted scheduler must not omit the preload setting.

The source path must not contain spaces. PostgreSQL's build system and repository scripts still assume shell-friendly paths in several places. A WSL filesystem inside the Linux distribution generally performs better and has more predictable permissions than a repository mounted from a Windows drive.

## Prepare a Linux development host

The root [`README.md`](../README.md) is the authoritative package list. On a Debian or Ubuntu development machine, the documented baseline is:

```bash
sudo apt update
sudo apt install \
  build-essential libtool libreadline-dev zlib1g-dev flex bison \
  libseccomp-dev libssl-dev clang pkg-config libpq-dev cmake \
  postgresql-client protobuf-compiler libprotobuf-dev \
  libcurl4-openssl-dev openssl python3-poetry lsof libicu-dev
```

This changes the host and therefore requires ordinary administrator review. `protoc` must be at least 3.15. Install Rust with the method recommended by the Rust project, and verify that `rustup show` selects the toolchain pinned in the repository. Python 3.11 or newer is required by the test tooling. The project uses Poetry to describe a single synchronized Python environment:

```bash
./scripts/pysync
```

Do not hand-install Python packages one by one until pytest starts. That produces an environment different from CI and turns dependency errors into misleading test failures. Likewise, clone with submodules when starting from a fresh repository:

```bash
git clone --recursive https://github.com/neondatabase/neon.git
cd neon
```

This book assumes the source is already present, so the clone command is a reproducibility reference, not a step to run inside the current checkout.

## Build a learning binary set

For a first build, use all available cores and retain visible errors:

```bash
make -j"$(nproc)"
```

The README often shows `-s` to reduce noise. Omitting it on the first attempt makes a failed compiler or linker command easier to diagnose. To produce a release build:

```bash
BUILD_TYPE=release make -j"$(nproc)"
```

Integration tests use failpoints and helper APIs compiled behind the `testing` feature. Build a separate test-capable binary set before invoking pytest:

```bash
CARGO_BUILD_FLAGS="--features=testing" make -j"$(nproc)"
```

The repository also defines `cargo build_testing` as a convenience for the Rust portion, but the full Make target remains important because computes need the patched PostgreSQL binaries and extensions. Build output normally appears under `target/{debug,release}`, `pg_install/v*`, and `build`.

If compilation fails, fix the first real error rather than deleting all artifacts immediately. Confirm the pinned toolchain, `protoc --version`, OpenSSL/pkg-config paths, submodules, available disk, and whether the checkout path is writable. `make distclean` is intentionally broad: it removes PostgreSQL build/install trees and Cargo artifacts. It is a last-resort rebuild operation, not routine troubleshooting.

## Start the miniature system

The first command writes a local repository under `.neon` with generated authentication keys, pageserver identity and configuration, safekeeper directories, broker state, endpoint storage, and storage-controller configuration:

```bash
cargo neon init
```

Then start the storage services:

```bash
cargo neon start
```

Create a tenant and initial timeline, making it the CLI default:

```bash
cargo neon tenant create --set-default --pg-version 17
```

Create and start the compute for production branch `main`:

```bash
cargo neon endpoint create ledger-primary --branch-name main --pg-version 17
cargo neon endpoint start ledger-primary
cargo neon endpoint list
```

The start command prints a connection string. With the documented default ports, a connection often looks like this, but use the emitted value rather than hard-coding it:

```bash
psql -h 127.0.0.1 -p 55432 -U cloud_admin postgres
```

Inside PostgreSQL, make a small durable observation using Harbor Bank's story. This is an infrastructure exercise, not a production-grade money-movement schema:

```sql
CREATE TABLE bank_accounts(
    account_id text PRIMARY KEY,
    balance_cents bigint NOT NULL
);
CREATE TABLE bank_transfers(
    transfer_id text PRIMARY KEY,
    from_account text NOT NULL,
    to_account text NOT NULL,
    amount_cents bigint NOT NULL CHECK (amount_cents > 0)
);
INSERT INTO bank_accounts VALUES
    ('acct-1001', 100000),
    ('acct-2002', 50000);

BEGIN;
UPDATE bank_accounts
SET balance_cents = balance_cents - 25000
WHERE account_id = 'acct-1001';
UPDATE bank_accounts
SET balance_cents = balance_cents + 25000
WHERE account_id = 'acct-2002';
INSERT INTO bank_transfers VALUES
    ('transfer-742', 'acct-1001', 'acct-2002', 25000);
COMMIT;

SELECT * FROM bank_accounts ORDER BY account_id;
SELECT *, pg_current_wal_flush_lsn() FROM bank_transfers;
```

Stop and restart only `ledger-primary`, then query the accounts and ledger row again. That is the smallest empirical demonstration that compute lifecycle and database durability have been separated. The transfer ID also illustrates the shape of an idempotency key, but this toy schema does not prove balanced journal entries, authorization, overdraft policy, or any other banking invariant.

When finished, stop the environment cleanly:

```bash
cargo neon stop
```

Do this before integration tests so manually running processes do not occupy their ports or write into state a test assumes it owns. Treat `.neon` as database state. Deleting it destroys the laboratory's tenants and endpoints. Nothing in this chapter requires deleting it.

## Read the generated deployment

Do not let the convenience CLI hide the system. After `init`, inspect the generated files:

```bash
find .neon -maxdepth 3 -type f -print | sort
sed -n '1,220p' .neon/config
find .neon -name pageserver.toml -o -name identity.toml
```

Locate process logs, PID files, ports, local remote-storage directories, and the vanilla PostgreSQL data directory used by the storage controller. Compare those paths with [`control_plane/src/local_env.rs`](../control_plane/src/local_env.rs). The exercise turns “the controller starts a cluster” into explicit contracts: which service advertises which address, which keys authenticate which channel, and which storage survives which process.

The default interactive environment uses one safekeeper and pageserver `no_sync` settings intended for speed. It demonstrates flow, not quorum durability or high availability. Tests can ask `NeonEnvBuilder` for three safekeepers, multiple pageservers, authentication, sharding, and local or mock-S3 remote storage. That is usually simpler and more reproducible than hand-writing a large `neon_local --config` file. Even a three-process test on one WSL host validates protocol behavior, not survival of an availability-zone failure; the host remains one fault domain and has no independent survivor capacity.

## Branch without copying a database

With `ledger-primary` running on `main`, make the fraud-model and migration-rehearsal branch from the current production point:

```bash
cargo neon timeline branch --branch-name risk-model-test
cargo neon timeline list
cargo neon endpoint create risk-model-test --branch-name risk-model-test --pg-version 17
cargo neon endpoint start risk-model-test
```

Connect to the child, verify `transfer-742`, create a scratch risk-results table, and insert a model result. Query `main` through `ledger-primary` and observe that the scratch relation does not exist there. The CLI output shows the ancestor timeline and branch LSN; the pageserver storage directories show that the branch did not begin as a physical copy of every relation. Chapter 11's `investigation` branch uses the same primitive at a historical point immediately before the suspicious transfer.

This lab validates user-visible copy-on-write semantics. It does not by itself prove GC retention, crash consistency, or physical space savings under every workload. Those claims require the focused integration tests from earlier chapters.

## Run narrow integration tests first

The wrapper [`scripts/pytest`](../scripts/pytest) supplies repository configuration around pytest. Run one node ID or one file before running thousands of permutations:

```bash
./scripts/pytest \
  test_runner/regress/test_neon_local_cli.py::test_neon_cli_basics \
  -s --log-cli-level=INFO
```

Test state and logs are written under `test_output`. By default, fixtures clean up large database files. Add `--preserve-database-files` when the files themselves are the subject of the lesson:

```bash
./scripts/pytest \
  test_runner/regress/test_remote_storage.py \
  -k backup_and_restore \
  --preserve-database-files
```

Selection uses ordinary pytest syntax. `-k` matches names, `-x` stops after the first failure, and `-n4` uses four workers when the host has enough CPU, memory, ports, and disk bandwidth. Performance tests are excluded from the default regression selection and should run serially on a quiet host.

The fixture model is worth studying. `neon_simple_env` creates a “cloud in a box” with a ready main branch. `NeonEnvBuilder` lets a test choose safekeeper count, authentication, remote storage, pageserver configuration, sharding, and failure injection before initialization. Each test gets isolated ports and state and tears down its processes. [`test_runner/README.md`](../test_runner/README.md) documents the environment variables for choosing binary directories, PostgreSQL versions, and output paths.

Some tests require a release build or specific PostgreSQL version. A representative invocation is:

```bash
DEFAULT_PG_VERSION=17 BUILD_TYPE=release \
  ./scripts/pytest test_runner/regress/test_normal_work.py
```

Do not assume a skipped test passed. Read skip reasons and markers, especially for real object storage, Linux-only I/O, sanitizers, and performance hardware.

## Unit tests, failpoints, and formal models

Rust crates use `cargo-nextest` in CI, and some no longer support plain `cargo test` as their primary runner. Once `cargo-nextest` is installed, select the smallest relevant package or test expression:

```bash
cargo nextest run -p pageserver
cargo nextest run -p safekeeper
```

Large packages can still be expensive. Use source-level test names and `-E` expressions when investigating one algorithm. Format and static checks are driven by [`pre-commit.py`](../pre-commit.py), `cargo fmt`, Clippy, Ruff, and mypy through repository scripts and CI; follow [`CONTRIBUTING.md`](../CONTRIBUTING.md) rather than assembling a competing command list.

Failpoints pause or fail exact transitions such as layer upload, index publication, timeline deletion, and reconciliation. A good crash-consistency test arranges a valid precondition, pauses at one boundary, kills or restarts the component, and asserts the invariant after recovery. Tests built without `--features testing` cannot expose these controls.

The safekeeper consensus design also has TLA+ specifications under [`safekeeper/spec`](../safekeeper/spec). Model checking and integration tests answer different questions. The model explores protocol state combinations under a simplified system; integration tests verify real serialization, files, sockets, and process lifecycle. Neither makes the other redundant.

## What was validated for this book

**Validation status: source-validated, with focused Rust tests executed.** During preparation, the PostgreSQL 14--17 submodules were initialized at their pinned revisions. `cargo test -p utils lsn::tests::test_lsn_strings --lib` passed its selected test, and `cargo test -p pageserver_api --lib` passed all 51 unit tests, including page-key, sharding, controller-model, and pagestream coverage. The repository layout, CLI source, Make targets, README instructions, integration-test names, OpenAPI files, and fixture documentation were also inspected.

The full `make` build, `cargo neon` process cluster, and Python integration labs were not run. This workspace did not have installed PostgreSQL distributions, `.neon` state, or a synchronized Python test environment. The generated Rust `target` directory therefore proves only the focused packages were compiled, not that deployable Neon binaries and patched PostgreSQL were built end to end. The longer commands above are repository-supported procedures rather than a claim that this checkout completed them.

That distinction is a useful engineering habit. A lab report should state the commit, platform, build profile, PostgreSQL version, exact command, and whether it ran. “Looks runnable from source” and “passed on this machine” are different evidence.

## Source trail

Build and local-start instructions are in [`README.md`](../README.md) and [`Makefile`](../Makefile). The local orchestrator is documented in [`control_plane/README.md`](../control_plane/README.md) and implemented under [`control_plane/src`](../control_plane/src). Test setup, selection, remote-storage backends, and fixture behavior are in [`test_runner/README.md`](../test_runner/README.md) and [`test_runner/fixtures/neon_fixtures.py`](../test_runner/fixtures/neon_fixtures.py).

Next: [20. Running Your Own Neon Cluster](20-running-your-own-neon-cluster.md).
