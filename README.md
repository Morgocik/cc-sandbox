# cc-sandbox

Run [Claude Code](https://claude.com/claude-code) inside a [bubblewrap](https://github.com/containers/bubblewrap)
sandbox that exposes only what Claude needs — your project, Claude's own state, and
a read-only slice of the system. Everything else on your machine stays invisible to it.

## Why

By default Claude Code can read and write anywhere your user account can. cc-sandbox
wraps it in `bwrap` with an explicit allowlist: the project directory and Claude's
config are read-write, the system is read-only, and the rest of `$HOME` is simply not
mounted — so it cannot be touched, leaked, or deleted.

## Requirements

- `bwrap` — the [bubblewrap](https://github.com/containers/bubblewrap) sandbox
  (Debian/Ubuntu: `apt install bubblewrap`, Fedora: `dnf install bubblewrap`,
  Arch: `pacman -S bubblewrap`)
- `claude` — the Claude Code CLI, on your `PATH` (or point `CLAUDE_BIN` at it)

## Install

```sh
./install.sh
```

The installer verifies that `bwrap` and `claude` are present (and tells you how to
install them if not), then copies `cc-sandbox` to `~/.local/bin` and the config
template to `$XDG_DATA_HOME/cc-sandbox` (default `~/.local/share/cc-sandbox`).
Make sure `~/.local/bin` is on your `PATH`.

## Usage

```sh
cd your-project
cc-sandbox init     # one-time: drop .cc-sandbox.conf, update .gitignore
cc-sandbox          # launch Claude Code, sandboxed
```

Any arguments are passed straight through to `claude`:

```sh
cc-sandbox --help
cc-sandbox -p "explain this repo"
```

## Configuration

`cc-sandbox init` drops a `.cc-sandbox.conf` in the project root. It is sourced as bash;
the list-valued settings are **bash arrays** (one quoted entry each, e.g.
`EXTRA_BIND_RO=("/a" "/b")`), so paths and values with spaces are handled correctly:

| Variable | Purpose |
|---|---|
| `EXTRA_BIND_RO` | Array of paths to mount **read-only** into the sandbox |
| `EXTRA_BIND_RW` | Array of paths to mount **read-write** |
| `EXCLUDE_PATHS` | Array of paths to **hide** from the sandbox (relative to the project root, or absolute). A directory becomes an empty tmpfs, a file an empty read-only mount. Only affects paths that exist at launch |
| `ENV_VARS` | Array of `KEY=VALUE` pairs to set inside the sandbox |
| `AUTO_UPDATE` | `true` (default) → run `claude update` on the host before launching. `false` → never update automatically |
| `UPDATE_CHECK_HOURS` | Minimum hours between update checks (default `24`) |
| `DOCKER` | `true` → mount the Docker socket and `~/.docker` so `docker` / `docker compose` work inside the sandbox. **WARNING:** the Docker socket gives root-equivalent access to the host |
| `DEBUG` | `true` → write the full `bwrap` command to `.cc-sandbox.log` and exit without launching |

`init` also adds `.cc-sandbox.conf` and `.cc-sandbox.log` to the project's `.gitignore`
(both are local/user-specific and should not be committed).

> **Security:** `.cc-sandbox.conf` is `source`d as bash **on the host, before** the
> sandbox is set up — with your full user privileges, outside any isolation. Only run
> `cc-sandbox` in project directories you trust: a hostile `.cc-sandbox.conf` in
> someone else's repo can execute arbitrary code on your machine.

## What the sandbox exposes

Everything below is the *complete* list of what Claude can see. Read-only unless noted.

| Path | Mode | Why exposed | Required? |
|---|---|---|---|
| `/usr` | ro | System binaries & libraries — Claude shells out to `git`, `rg`, `bash`, etc. | **Yes** |
| `/lib`, `/bin` | ro | Shells and libraries on split-`usr` systems; on merged-`usr` these are symlinks into `/usr` but the paths must still exist inside | **Yes** |
| `/lib64` | ro | The ELF dynamic linker (`/lib64/ld-linux-x86-64.so.2`) is hard-coded into every dynamically-linked binary | **Yes** |
| `/etc/resolv.conf` | ro | DNS servers — resolved via `readlink -f`, so it works with systemd-resolved, NetworkManager, or a plain file | **Yes** — no DNS, no API |
| `/etc/ssl/certs`, `/etc/pki` | ro | CA certificates for TLS; Claude talks HTTPS to the API | **Yes** — no certs, no TLS |
| `/etc/hosts` | ro | Host/localhost name resolution | Optional — degrades gracefully |
| `/etc/localtime` | ro | Local timezone — without it git commits inside the sandbox are stamped UTC instead of your local offset | Optional — falls back to UTC |
| `/etc/passwd`, `/etc/group` | ro | UID→name lookups; some tools (`git`) warn without an entry | Optional but recommended |
| `~/.local/share/claude`, `~/.local/bin/claude` | ro | Claude's own binary and its version store — read-only so the agent cannot rewrite the executable your host runs. See [Updates](#updates) | **Yes** — this is the binary being launched |
| `~/.claude` | **rw** | Claude's state: **auth** (`.credentials.json`), sessions, history, projects, cache, plugins, memory | **Yes** — without it Claude is logged out and stateless |
| `~/.claude.json` | **rw** | Config & metadata: `userID`, account info, onboarding flags, per-project trust & history | **Yes** for a seamless experience (not auth — that lives in `~/.claude`) |
| `~/.gitconfig`, `~/.config/git` | ro | Global git identity & config — Claude shells out to `git`; without it commits fail with "Author identity unknown" | Optional — only if it exists on the host |
| `$PWD` | **rw** | The project you're working on | **Yes** — the whole point |
| `/proc` | proc | Process filesystem — required by Node and many tools | **Yes** |
| `/dev` | dev | Minimal device nodes (`/dev/null`, `/dev/urandom`, tty) | **Yes** |
| `/tmp` | tmpfs | Scratch space, isolated and wiped when the sandbox exits | **Yes** |

`$PWD` is mounted whole, but you can carve paths back out with `EXCLUDE_PATHS` (see
[Configuration](#configuration)) — useful for keeping secrets like `.env` out of the
sandbox even though they live in the project. Hidden directories appear empty and
files appear blank; the real contents stay invisible and unmodifiable. This only
covers paths that exist when the sandbox launches.

The sandbox runs with `--unshare-all --share-net`: isolated PID/IPC/etc. namespaces,
but network **is** shared (Claude needs to reach the API).

## Updates

Claude's native updater writes the new build into `~/.local/share/claude/versions/`
and re-points the `~/.local/bin/claude` symlink at it. Both live in the read-only part
of the sandbox, so an update started from inside a session always fails — and it fails
silently, leaving `"status":"install_failed"` in `~/.claude/.last-update-result.json`
while the session keeps running an increasingly stale build.

So the launcher updates on the host instead. Before any mounts are built it runs
`claude update`, at most once every `UPDATE_CHECK_HOURS` (default 24, tracked by a
stamp file in `~/.cache/cc-sandbox/`). The symlink is resolved when `bwrap` mounts it,
so a version installed by that check is the one the session gets. A failed check —
offline, release channel down — prints a warning and launches the installed version;
it does not block the session. Inside the sandbox `DISABLE_AUTOUPDATER=1` is set, so
Claude does not retry an update that cannot succeed there.

Both the installation and the stamp file are per-user, not per-project: the interval
counts once across every project you launch, and `AUTO_UPDATE=false` only suppresses
checks started from that one project — any other project still updates the shared
binary. To hold a version, set it everywhere and update by hand with `claude update`
from a normal host terminal.

## Debug mode

To inspect the exact `bwrap` invocation without launching Claude, set `DEBUG=true` in
`.cc-sandbox.conf` and run `cc-sandbox`. The command is written to `.cc-sandbox.log`
in the project and the script exits.

The log is created with mode `0600` because it embeds every `--setenv KEY VALUE` pair
from `ENV_VARS` — if you put a token or API key there, its value lands in
`.cc-sandbox.log` in plaintext. It is `.gitignore`d; delete it once you're done
debugging rather than leaving it in the tree.
