# CLI

Generated from [go-cli-sdk-template](https://github.com/standards-lab/go-cli-sdk-template).

## After generation

Four steps localize the CLI's identity:

1. Rename `cmd/app` to the command's name, and the `./cmd/app` the integration harness builds
   (`integration/harness.go`) with it.
2. Rename the root command `"app"` in `New` (`internal/app/app.go`), with its summary.
3. Rename `envPrefix` in `internal/app/infrastructure.go`, the single constant every `APP_*`
   environment-variable name derives from, and the harness's `envPrefix` with it.
4. Rewrite this README for the CLI.

Licensing and release automation are yours to define; CI arrives working
(`.github/workflows/ci.yml`).

## Getting started

[mise](https://mise.jdx.dev/) provisions the toolchain and runs the tasks:

```sh
mise trust && mise install
go run ./cmd/app            # the root help, exit code 2
go run ./cmd/app version    # (devel)
```

`go install ./cmd/app` puts the binary on your `PATH`; an installed release prints its module
version. The help (`-h`, `--help`, or no command) and a usage error read no configuration; a
command that declares graph nodes reads `APP_*` variables, such as `APP_SHUTDOWN_TIMEOUT`, and
validates them before it runs.

## Tasks

Each task runs the command in its row. The plain commands work without mise. The scripts
behind `check`, `currency`, and `upgrade` read the module list (`GO_MODULES`), the held pins
(`HOLDS`, one `<name> <pinned>: <reason>` line each, empty by default), and the project root
(`MISE_PROJECT_ROOT`) that mise sets, so run those tasks through mise:

| Task | Command | What it does |
|------|---------|--------------|
| `mise run check` | `bash scripts/check.sh` | The one read-only check, as CI runs it: build, vet, `gofmt -l`, `go fix -diff`, `go mod tidy -diff`, `go test -race`, and `golangci-lint run`, one step script each under `scripts/check/`, stopping at the first that fails; then `lint-context` and `lint-references` at the project root and, when the project is nested in a git repository, at its top level |
| `mise run currency` | `bash scripts/currency.sh report` | Report every mise tool, go directive, toolchain line, direct and tool requirement, and action pin behind its latest, a held one with its reason; exits non-zero when any it reports is not held |
| `mise run upgrade` | `bash scripts/currency.sh upgrade` | Move every trailing pin but a held one: the mise tools, then each module's go directive and requirements, with a tidy, then the action pins of the project's workflows and, when the project is nested, the git top level's |
| `mise run build` | `go build -o bin/ ./...` | Build the CLI's commands into the git-ignored `bin/` |
| `mise run integration` | `go test -race -count=1 -tags integration ./integration/` | Run the integration tier against the built CLI |
| `mise run fmt` | `gofmt -w .` | Format the source |
| `mise run tidy` | `go mod tidy` | Reconcile module requirements |

Every task is inline and runs its script through `bash`, so a generated copy runs every task
even though `gonew` writes its files without the executable bit.

The agent tasks `test`, `vet`, and `lint` each run one step script of the check.
`mise.agent.toml`, the `agent` profile, defines them, and mise loads it only where
`MISE_ENV=agent` is set; `.claude/settings.json` sets it for Claude Code.

## Testing

The CLI has two test tiers. The unit tier is hermetic and runs on every pull request:
`go test -race ./...`.
`internal/app`'s tests run the App in process over buffers, with the fixtures in
`internal/apptest`: `Builds` records the nodes a run builds, and `Halt` stops a run before
anything starts. `internal/app`'s graph tests check the composition itself: each `Nodes` field
names its node (go-core's `graphtest.CheckNames`), and every leaf command, as the root's
`Leaves` yields it, builds its nodes without dropping an order between layers, so a command
mounted later is checked too. The integration tier is the `integration` package: an untagged
harness that builds `cmd/app` once and runs it as a subprocess, one shot at a time, over
go-core's `process/processtest`. Under the `integration` build tag, the suite asserts the CLI
through its arguments, its two output streams, and its exit code. CI runs it on every push to
main and on demand, below the per-pull-request rate of the unit tier by design; a release is cut
only from a main whose run has passed.

Tests are black-box: a package's unit tests live in its `test/` directory
(`internal/app/test/`, `internal/apptest/test/`), in the package's `_test` package, which
golangci-lint's `testpackage` enforces, driving the exported API. `export_test.go` is the one
white-box file allowed, and only to export a clock or probe hook the API cannot reach
deterministically; it and the tests that use its hook stay beside the source.

## Building out the CLI

The composition root, `internal/app`, is laid out as one file per layer of the architecture,
and those files are the build points:

- `infrastructure.go` for the configuration and the services the CLI composes on
- `domain.go` for the domain services and their commands

Each layer file defines its layer's nodes on go-core's dependency graph, in its define function
(`defineInfrastructure`, `defineDomain`), and owns its mount (`mountDomain`). The `Nodes` value
holds one handle per node, each named for its field. A command declares the nodes it reads
with `Use`. `App.Run` hands the tree to go-cli-sdk's `cli.Program`, whose dispatcher builds only
those nodes, with the lifecycle configuration, when the command runs, and shuts them down when
it returns. `cmd/app` is the entrypoint alone.

## Scenarios

A scenario is a narrated, guided tour of the CLI's own commands, run as
`<cli> scenario <name>`. The template has none; go-cli-sdk's
[`scenario`](https://pkg.go.dev/github.com/standards-lab/go-cli-sdk/scenario) package runs them.
To opt in:

1. Add a root-level `scenarios` package holding the CLI's `scenario.Scenario` values, built
   over the node handles it is given.
2. Add a scenario layer file, `internal/app/scenario.go`, that mounts
   `scenario.Commands(...)` at the root with `root.Add`, and ends the root's `Footer` with
   `scenario.WriteListing` over the same scenarios, so the root help lists them too.

The `scenario` package docs state how a step reads its nodes, the narration, and when a run
stops.
