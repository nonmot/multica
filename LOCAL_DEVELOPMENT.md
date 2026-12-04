# Running Multica from this checkout

This guide runs a local Multica stack from this checkout and connects a local
agent daemon to it. It does not store credentials, tokens, or machine-specific
paths in the repository.

## Start the local stack

From the repository root, start the API, web app, and daemon together:

```bash
make up C=api,web,daemon
```

This creates or reuses an isolated development environment for the checkout,
including its database and CLI profile. It prints the web URL and the profile
it created. Check the result at any time with:

```bash
make status
```

Useful lifecycle commands:

```bash
make down       # stop processes but keep the environment and database
make destroy    # remove the environment, including its database and profile
```

`make up` without `C=api,web,daemon` starts only the API and web app.

## Start or restart an existing daemon

Use the persistent CLI binary, not `go run`. The daemon re-executes its own
binary to prepare task environments. A daemon started from `go run` eventually
points at a temporary executable which Go removes, causing task failures such
as `fork/exec .../go-build.../exe/multica: no such file or directory`.

First identify the intended profile. The profile's `config.json` is stored
under `~/.multica/profiles/`; an unknown profile error also prints the known
profile names. Then use the built binary:

```bash
server/bin/multica daemon status --profile <profile>
server/bin/multica daemon restart --profile <profile>
```

For example, a local Desktop profile might be named
`desktop-localhost-13000`:

```bash
server/bin/multica daemon restart --profile desktop-localhost-13000
```

`make daemon` always targets the `local` profile. It is appropriate only when
that profile exists; otherwise invoke `server/bin/multica` with the explicit
profile as above.

## Build the persistent CLI

`make up C=api,web,daemon` builds `server/bin/multica` automatically. If the
binary is missing or the source changed, build it before restarting the daemon:

```bash
make build
```

If this shell uses `mise` for Go, ensure its shims precede Homebrew or another
Go installation in `PATH`. Mixed Go tool binaries and standard libraries cause
errors like `compile: version ... does not match go tool version ...`.

For a one-off build with the repository's configured Go release:

```bash
mise exec go@1.25.14 -- make build
```

## Verify Desktop can dispatch tasks

After restarting, confirm the daemon is running and has registered runtimes:

```bash
server/bin/multica daemon status --profile <profile>
```

The daemon log for a profile is at:

```text
~/.multica/profiles/<profile>/daemon.log
```

Look for a connected task-wakeup WebSocket and `registered runtime` entries.
If Desktop can create a task but it immediately fails during preparation,
verify that the daemon command shown by `daemon status` or `ps` starts with
`server/bin/multica`, rather than a path under `go-build`.
