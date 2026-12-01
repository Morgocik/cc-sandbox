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
- `curl` — optional; the launcher uses it to check for Claude updates before launching
  (see [Updates](#updates)). Without it the check is skipped

## Install

```sh
./install.sh
```

The installer verifies that `bwrap` and `claude` are present (and tells you how to
install them if not), warns when `curl` is missing, then copies `cc-sandbox` to
`~/.local/bin` and the config template to `$XDG_DATA_HOME/cc-sandbox` (default
`~/.local/share/cc-sandbox`). It also writes `~/.config/cc-sandbox/config` for your
per-user settings, leaving an existing one untouched, and adds `.cc-sandbox.conf` and
`.cc-sandbox.log` to your global gitignore (`core.excludesFile` if set, otherwise
`~/.config/git/ignore`). Make sure `~/.local/bin` is on your `PATH`.

## Usage

```sh
cd your-project
cc-sandbox init     # one-time: drop .cc-sandbox.conf
cc-sandbox          # launch Claude Code, sandboxed
```

Any arguments are passed straight through to `claude`:

```sh
cc-sandbox --help
cc-sandbox -p "explain this repo"
```

## Configuration

Settings live in two files: your user config sets the defaults for every project, and
each project's own file overrides whatever it needs to.

### Per project

`cc-sandbox init` drops a `.cc-sandbox.conf` in the project root. It is sourced as bash;
the list-valued settings are **bash arrays** (one quoted entry each, e.g.
`EXTRA_BIND_RO=("/a" "/b")`), so paths and values with spaces are handled correctly:

| Variable | Purpose |
|---|---|
| `EXTRA_BIND_RO` | Array of paths to mount **read-only** into the sandbox |
| `EXTRA_BIND_RW` | Array of paths to mount **read-write** |
| `EXCLUDE_PATHS` | Array of paths to **hide** from the sandbox (relative to the project root, or absolute). A directory becomes an empty tmpfs, a file an empty read-only mount. Only affects paths that exist at launch |
| `ENV_VARS` | Array of `KEY=VALUE` pairs to set inside the sandbox |
| `DOCKER` | `true` → mount the Docker socket and `~/.docker` so `docker` / `docker compose` work inside the sandbox. **WARNING:** the Docker socket gives root-equivalent access to the host |
| `IDE` | `true` → make `/ide` work (connect to Cursor / VS Code). Shares the host's PID namespace. **WARNING:** this breaks the filesystem isolation — see [Namespaces](#namespaces) |
| `BROWSER` | `true` → make the "Claude in Chrome" extension work. Shares the host's PID namespace and mounts the extension's socket directory. **WARNING:** this breaks the filesystem isolation — see [Namespaces](#namespaces) — and lets the sandbox drive your real browser with all its sign-ins |
| `DEBUG` | `true` → write the full `bwrap` command to `.cc-sandbox.log` and exit without launching |

`.cc-sandbox.conf` and `.cc-sandbox.log` are local and may hold secrets, so the installer
puts them in your global gitignore; the project's own `.gitignore` is never touched.
`init` warns when git does not ignore them — re-run `./install.sh`, or add them to an
ignore file if the repo sets its own `core.excludesFile`. To share a config on purpose,
commit it with `git add -f .cc-sandbox.conf`.

> **Security:** `.cc-sandbox.conf` is `source`d as bash **on the host, before** the
> sandbox is set up — with your full user privileges, outside any isolation. Only run
> `cc-sandbox` in project directories you trust: a hostile `.cc-sandbox.conf` in
> someone else's repo can execute arbitrary code on your machine.

### Per user

`~/.config/cc-sandbox/config` (or `$XDG_CONFIG_HOME`) is written by the installer and
holds the defaults for every project you launch. It is sourced before the project's
`.cc-sandbox.conf`, so a project overrides whatever it sets itself; any variable from
the table above is valid here too. Its own concern is updates, which replace one
Claude installation shared by every sandbox:

| Variable | Purpose |
|---|---|
| `AUTO_UPDATE` | `true` (default) → check for a newer Claude on the host before launching, and offer to install it. `false` → leave the installed version alone |
| `UPDATE_CHECK_HOURS` | Minimum hours between update checks (default `24`) |

Both can be set per project as well — `AUTO_UPDATE=false` in one `.cc-sandbox.conf`
keeps that project from touching the version while the others keep checking.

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
| `/etc/alternatives` | ro | `update-alternatives` symlink farm — on Debian/Ubuntu `awk`, `which`, `vi`, `cc`, `editor`, `pager` and ~60 more are symlinks through it; without it they dangle with `command not found` | Optional — skipped on distros without it |
| `/etc/os-release` | ro | Distro identification — install scripts (Docker, NodeSource, rustup, nvm) source it to pick a repo or binary | Optional — such scripts fail or pick the wrong build without it |
| `~/.local/share/claude`, `~/.local/bin/claude` | ro | Claude's own binary and its version store — read-only so the agent cannot rewrite the executable your host runs. See [Updates](#updates) | **Yes** — this is the binary being launched |
| `~/.claude` | **rw** | Claude's state: **auth** (`.credentials.json`), sessions, history, projects, cache, plugins, memory. `~/.claude/ide` is the exception: the lock files editors write for `/ide` hold a token for the editor's tool server, so without `IDE=true` it is an empty tmpfs. With `IDE=true` it is read-only, so a sandboxed session cannot delete those locks, nor plant one that unsandboxed sessions would connect to | **Yes** — without it Claude is logged out and stateless |
| `~/.claude.json` | **rw** | Config & metadata: `userID`, account info, onboarding flags, per-project trust & history | **Yes** for a seamless experience (not auth — that lives in `~/.claude`) |
| `~/.gitconfig`, `~/.config/git` | ro | Global git identity & config — Claude shells out to `git`; without it commits fail with "Author identity unknown" | Optional — only if it exists on the host |
| Global gitignore | ro | The file `core.excludesFile` points to in your global git config, when it lies outside `~/.config/git` — without it git inside the sandbox ignores none of its patterns | Optional — only if it exists on the host |
| `$SSH_AUTH_SOCK` | ro | SSH agent socket — `git fetch`/`push` over SSH authenticate through the host agent; private keys are never mounted. While the agent holds a key, anything in the sandbox can authenticate as you over SSH | Optional — only if the agent is running; needs a loaded key (`ssh-add -l`) |
| `$XDG_RUNTIME_DIR/cc-socks` | **rw** | Only with `BROWSER=true`. Claude's per-session socket (`<pid>.sock`). The browser extension's native host runs outside the sandbox and connects here; without this mount the extension never sees the session. The rest of the runtime dir (dbus, keyring, IDE sockets) stays unmounted | **Yes** for the browser extension |
| `<browser profile>/Extensions/fcoeoabgfenejglbffodgkkbkcdhcgfn` | ro | Only with `BROWSER=true`. The directory Claude lists to decide the Chrome extension is installed, in the `Default` and `Profile *` profiles of Chrome (stable, beta, unstable), Brave, Chromium (including the snap), Edge, Vivaldi and Opera. Only this directory is mounted, for profiles where it exists. The rest of the browser profile stays hidden | **Yes** for "Claude in Chrome" to show the extension as installed |
| `~/.ssh/known_hosts` | ro | Verified host keys — without it every SSH remote fails with "Host key verification failed". Read-only, so a host missing from it is rejected, not trusted on first use | Optional — only if it exists on the host |
| `$PWD` | **rw** | The project you're working on | **Yes** — the whole point |
| `/proc` | proc | Process filesystem — required by Node and many tools | **Yes** |
| `/dev` | dev | Minimal device nodes (`/dev/null`, `/dev/urandom`, tty) | **Yes** |
| `/tmp` | tmpfs | Scratch space, isolated and wiped when the sandbox exits | **Yes** |

`$PWD` is mounted whole, but you can carve paths back out with `EXCLUDE_PATHS` (see
[Configuration](#configuration)) — useful for keeping secrets like `.env` out of the
sandbox even though they live in the project. Hidden directories appear empty and
files appear blank; the real contents stay invisible and unmodifiable. This only
covers paths that exist when the sandbox launches.

### Namespaces

By default the sandbox runs with `--unshare-all --share-net`: isolated PID, IPC,
UTS, user and cgroup namespaces, but network **is** shared (Claude needs to reach
the API).

`IDE=true` or `BROWSER=true` keeps the host's PID namespace instead, because both
features need to see host pids: `/ide` checks the editor with `kill(pid, 0)` and
`/proc`, and the browser extension's native host checks the session socket's name
against the peer pid. In a private PID namespace both show up as disconnected.

**Sharing the PID namespace breaks the filesystem isolation.** Your other processes
(your shell, the editor, the browser) run as the same user as the sandbox, so the
kernel lets the sandbox use their `/proc` entries: `/proc/<pid>/root` exposes your
whole filesystem, read-write; `/proc/<pid>/environ` your environment variables,
tokens included; `/proc/<pid>/fd` the files they have open. The sandbox can also
signal (kill) those processes. With either option on, treat the sandbox as a guard
against accidents, not as isolation. Turn them on only in projects that need them.

With `IDE=true` the sandbox can also read the token in the `/ide` lock files, and the
network is shared, so it can use every tool the editor offers Claude.

`SSH_ASKPASS` and `SSH_ASKPASS_REQUIRE` are removed from the environment: the sandbox
has no display, so a graphical askpass could only fail. A prompt ssh would show (an
unknown host key, a locked key) ends in ssh's own error instead.

## Updates

Claude's native updater writes the new build into `~/.local/share/claude/versions/`
and re-points the `~/.local/bin/claude` symlink at it. Both live in the read-only part
of the sandbox, so an update started from inside a session always fails — and it fails
silently, leaving `"status":"install_failed"` in `~/.claude/.last-update-result.json`
while the session keeps running an increasingly stale build.

So the launcher updates on the host instead. Before any mounts are built it asks the
release channel which version is current — the channel is `autoUpdatesChannel` from
`~/.claude/settings.json`, `~/.claude/settings.local.json` or
`/etc/claude-code/managed-settings.json`, later files winning, `stable` when none sets
it — at most once every `UPDATE_CHECK_HOURS` (default 24, tracked by a stamp file in
`~/.cache/cc-sandbox/`). Unless the channel reports a version above the installed one
the launch proceeds untouched; a build ahead of its channel (`latest` installed while
`stable` is checked) is left alone. Otherwise the launcher asks whether to update now,
and runs `claude update` on a yes; declining launches the installed version and asks
again after the interval. The symlink is resolved when `bwrap` mounts it, so a version
installed by that check is the one the session gets.

The native installer downloads a build of several hundred megabytes and prints nothing
while it does, so the launcher relays the updater's output with a running clock beneath
it — a wait that long otherwise reads as a hang. Without a terminal (cron, scripts)
there is no prompt and no clock; the update just runs. A failed check — offline,
release channel down — prints a warning and launches the installed version; it does not
block the session. Inside the sandbox `DISABLE_AUTOUPDATER=1` is set, so Claude does
not retry an update that cannot succeed there.

The installation and the stamp file are shared by every project, so the interval counts
once across all of them: a project with `UPDATE_CHECK_HOURS=1` makes the check hourly
for the whole machine, and projects with a longer interval simply find it already done.
`AUTO_UPDATE=false` in `~/.config/cc-sandbox/config` holds the installed version
everywhere, in one project's `.cc-sandbox.conf` just there. Update by hand with
`claude update` from a normal host terminal.

## Debug mode

To inspect the exact `bwrap` invocation without launching Claude, set `DEBUG=true` in
`.cc-sandbox.conf` and run `cc-sandbox`. The command is written to `.cc-sandbox.log`
in the project and the script exits.

The log is created with mode `0600` because it embeds every `--setenv KEY VALUE` pair
from `ENV_VARS` — if you put a token or API key there, its value lands in
`.cc-sandbox.log` in plaintext. The installer adds it to your global gitignore;
delete it once you're done debugging rather than leaving it in the tree.
