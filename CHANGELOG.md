# Changelog

All notable changes to the `github.com/standards-lab/go-cli-sdk-template/template` module are
documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the module adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html). A
generated CLI starts its own changelog; this one records the template's.

## [Unreleased]

## [v0.5.0] - 2026-12-10

A generated CLI's `currency` and `upgrade` tasks run one script, `scripts/currency.sh`, the
organization's shared currency script, which holds a pin the `HOLDS` list names and moves the
workflows' action pins as well. The module depends on
`github.com/standards-lab/go-core v0.15.0` and `github.com/standards-lab/go-cli-sdk v0.5.0`.
go-cli-sdk v0.5.0's one break is go-core's `EventKind.Raise` taking a trailing
`event.RaiseOptions`, which a project that took the template's v0.4.0 already meets.

### Changed

- `currency` reports, and `upgrade` moves, the mise tools, each module's go directive, toolchain
  line, and direct and tool requirements, and the action pins of the project's workflows and,
  when the project is nested in a git repository, its top level's; `upgrade` now moves the
  action pins too.
- The go-core pin moves to v0.15.0 (from v0.14.0) and the go-cli-sdk pin to v0.5.0 (from
  v0.4.0); nothing in the template changes.
- CI's workflow runs `jdx/mise-action` v5.6.0 (from v5.4.0).
- `mise.toml` pins marathon 0.27.0 (from 0.25.0), Go 1.27.5 (from 1.27.4), and golangci-lint
  2.16.0 (from 2.15.0).

### Removed

- `scripts/upgrade.sh`, which `scripts/currency.sh upgrade` replaces.

### Migrating from v0.4.0

- Copy `scripts/currency.sh` over the old one and delete `scripts/upgrade.sh`, which it replaces.
- Point `mise.toml`'s `currency` task at `bash scripts/currency.sh report` and its `upgrade`
  task at `bash scripts/currency.sh upgrade`; the script takes the mode as its one argument and
  exits 2 without it.
- Add `HOLDS` to `mise.toml`'s `[env]`, a multi-line string with one `<item> <pin>: <reason>`
  line per held pin, empty (`HOLDS = '''` and `'''` on the next line) when nothing is held.
  `currency` reports a held pin with its reason without failing, and `upgrade` leaves it.

## [v0.4.0] - 2026-11-28

A generated CLI takes the organization's layout, in which what a person reads stays apart from
what an agent uses: unit tests sit in each package's `test/`, the check's sub-steps are agent
tasks in the `agent` profile, and `build` writes to `bin/`. The module depends on
`github.com/standards-lab/go-core v0.14.0` and `github.com/standards-lab/go-cli-sdk v0.4.0`.

A generated CLI that ports this release meets go-core v0.13.0's change to `EventKind.Raise`,
which takes a trailing `event.RaiseOptions`; go-core's
[Migrating from v0.12.0](https://github.com/standards-lab/go-core/blob/main/CHANGELOG.md#migrating-from-v0120) lists it.

### Changed

- The go-core pin moves to v0.14.0 (from v0.12.0); nothing in the template changes.
- CI's workflow runs `jdx/mise-action` v5.4.0 (from v5.2.10).
- `mise.toml` pins marathon 0.25.0 (from 0.22.0).
- Each package's unit tests move to its `test/` directory: `internal/app/test/` and
  `internal/apptest/test/`.
- A person's tasks are `check`, `currency`, `upgrade`, `build`, `integration`, `fmt`, and `tidy`,
  every one inline, so a generated copy runs them without executable bits. `check` runs
  `scripts/check.sh` and the step scripts under `scripts/check/`, and `upgrade` runs
  `scripts/upgrade.sh`, both through `bash`.
- `build` writes the CLI's commands to the git-ignored `bin/`.
- The `agent` profile, `mise.agent.toml`, loaded where `MISE_ENV=agent` is set, holds the agent
  tasks `test`, `vet`, and `lint`, each one step of the check.
- `.claude/settings.json` sets `MISE_ENV=agent`, and `.gitignore` lists `.agent/state/` and
  `mise.local.toml`.

## [v0.3.1] - 2026-11-21

A generated CLI inherits the organization's development harness: its check runs marathon's
context lints, its suppressions name their linter and reason, and its comments are held to the
five kinds. The module's requirements are unchanged.

### Changed

- CI's workflow runs `jdx/mise-action` v5.2.10.
- golangci-lint enables `nolintlint`: a `//nolint` directive names the linter it suppresses and
  gives a reason.
- `mise.toml` pins marathon 0.22.0, and `mise run check` ends with `lint-context` and
  `lint-references` in the project and, when it is nested in a git repository, at its top level.
- Comments are held to the five kinds: in-body comments, unexported-identifier docs and
  test-function docs are removed, and their reasoning moves to the package docs (the
  `internal/app` doc covers its infrastructure and domain services) and the READMEs.
- The starter README gains the testing and integration-tier reasoning that sat in comments: tests
  are black-box under `testpackage`, and a release is cut only from a main whose integration run
  has passed.
- The generation steps change into the new directory and run `git init`, which the check's
  `lint-references` needs to read the repository's files.

## [v0.3.0] - 2026-11-12

The template moves onto go-core v0.12.0 and go-cli-sdk v0.4.0. The template's own code is
unchanged: it calls none of the forms either release changes. The module depends on
`github.com/standards-lab/go-core v0.12.0` and `github.com/standards-lab/go-cli-sdk v0.4.0`.

A generated CLI that ports this release from v0.2.0 also takes the libraries' own changes since
its previous pins; the [go-core](https://github.com/standards-lab/go-core/blob/main/CHANGELOG.md)
and [go-cli-sdk](https://github.com/standards-lab/go-cli-sdk/blob/main/CHANGELOG.md) CHANGELOGs
list them, with go-core's
[Migrating from v0.11.0](https://github.com/standards-lab/go-core/blob/main/CHANGELOG.md#migrating-from-v0110)
and go-cli-sdk's
[Migrating from v0.3.0](https://github.com/standards-lab/go-cli-sdk/blob/main/CHANGELOG.md#migrating-from-v030).
Porting meets these:

- `cli.StringsVar(fs, &tags, "tag", def, usage)` becomes
  `fs.Var(cli.StringsValue(&tags, def), "tag", usage)`; `cli.StringsVar` is removed.
- `reactor.New` and `event.NewRecorder` take a trailing `reactor.Options` and `event.Options`
  in place of variadic option functions; a call with no option passes the zero value.
  `reactor.CancelWithin` returns a `time.Duration`, set as `reactor.Options.CancelAfter`.

### Changed

- **Breaking:** the go-core pin moves to v0.12.0 (from v0.11.0) and the go-cli-sdk pin to v0.4.0
  (from v0.3.0), with the porting list above.

## [v0.2.0] - 2026-11-11

The template moves onto go-core v0.11.0 and go-cli-sdk v0.3.0: the command tree runs as a
`cli.Program`, each node is named for its `Nodes` field, and graph tests check those names and
every leaf command's layer order. The module depends on
`github.com/standards-lab/go-core v0.11.0` and `github.com/standards-lab/go-cli-sdk v0.3.0`.

A generated CLI that ports this release from v0.1.0 also takes the libraries' own changes since
its previous pins; the [go-core](https://github.com/standards-lab/go-core/blob/main/CHANGELOG.md)
and [go-cli-sdk](https://github.com/standards-lab/go-cli-sdk/blob/main/CHANGELOG.md) CHANGELOGs
list them, and go-core's
[Migrating from v0.10.0](https://github.com/standards-lab/go-core/blob/main/CHANGELOG.md#migrating-from-v0100)
covers the graph a CLI defines. Porting meets these:

- `cli.Run(ctx, root, args, streams, cli.WithGraph(g, cfg))` becomes
  `cli.Program{Root: root, Graph: g, LifecycleConfig: cfg}.Run(ctx, args, streams)`;
  `cli.Run` and `cli.WithGraph` are removed. `App.Run` makes that call.
- Each node is named for its `Nodes` field, its words lowercased and spaced, so
  `LifecycleConfig` holds `"lifecycle config"`, and no comment repeats the name.
  `TestGraph_NodesNamedByTheirFields` checks the rule with go-core's `graphtest.CheckNames`; a
  node whose name differs from its field fails it.
- `TestGraph_LeafLayers` builds every leaf command, as the root's `Command.Leaves` yields it,
  from the nodes its path declares, and fails on a dropped `graph.After` with the layer table.
  A command mounted later is checked without a change to the test.
- A `Monitored` value's failure while a command runs is reported on one line,
  `<path>: run: <node>: <error>`, with no `context canceled` line before it (go-cli-sdk
  v0.3.0). A test that matches the old stderr changes.

### Added

- `internal/app/graph_test.go`: `TestGraph_NodesNamedByTheirFields`, and
  `TestGraph_LeafLayers` with `TestGraph_LeafLayersGuardFails`, which proves the layer check
  fails on a dropped order.

### Changed

- **Breaking:** the go-core pin moves to v0.11.0 (from v0.8.0) and the go-cli-sdk pin to v0.3.0
  (from v0.2.0), with the porting list above.
- The `Nodes` fields carry no name comments; `internal/app/doc.go`, both READMEs, and `App.Run`'s
  comment describe the field-name rule, the graph tests, and `cli.Program`. An App still runs
  one command at a time, now because each dispatch restores the flags the previous one set.
- `apptest.Builds` reads each built node's name from the `graph.Ref` that `Graph.Observe`
  reports.

## [v0.1.0] - 2026-10-12

The first release. A generated CLI starts as a minimal runnable command-line program on
`github.com/standards-lab/go-core v0.8.0` and `github.com/standards-lab/go-cli-sdk v0.2.0`, with
`mise.toml` pinning Go 1.27.2.

### Added

- `cmd/app`, the entrypoint: the signal context and one call into the composition root.
- `internal/app`, the composition root: `New` describes go-core's dependency graph with no I/O
  and builds the command tree on go-cli-sdk, one file per layer (`infrastructure.go`,
  `domain.go`) and the `version` command. The lifecycle configuration is a graph node read from
  `APP_SHUTDOWN_TIMEOUT` and validated before a command runs; each command builds only the nodes
  it declares with `Use`. `App.Graph`, `App.Nodes`, and `App.Root` publish the composition.
- `internal/apptest`, the fixtures internal/app's tests share: `Recorder`, `Builds`, `Halt`, and
  `ErrHalted`.
- `integration`, the integration tier: a harness that builds `cmd/app` once and runs it one shot
  at a time on go-core's `processtest`, and the suite under the `integration` build tag.
- The mise tasks (`check`, `integration`, `currency`, `upgrade`, and the plain-command
  wrappers), the CI workflow, and the starter README with the identity steps and the scenario
  opt-in.

[Unreleased]: https://github.com/standards-lab/go-cli-sdk-template/compare/template/v0.5.0...HEAD
[v0.5.0]: https://github.com/standards-lab/go-cli-sdk-template/compare/template/v0.4.0...template/v0.5.0
[v0.4.0]: https://github.com/standards-lab/go-cli-sdk-template/compare/template/v0.3.1...template/v0.4.0
[v0.3.1]: https://github.com/standards-lab/go-cli-sdk-template/compare/template/v0.3.0...template/v0.3.1
[v0.3.0]: https://github.com/standards-lab/go-cli-sdk-template/compare/template/v0.2.0...template/v0.3.0
[v0.2.0]: https://github.com/standards-lab/go-cli-sdk-template/compare/template/v0.1.0...template/v0.2.0
[v0.1.0]: https://github.com/standards-lab/go-cli-sdk-template/releases/tag/template/v0.1.0
