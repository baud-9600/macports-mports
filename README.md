# MacPorts port overlay

[![Open Weights Endorsed](https://kongeskog.github.io/boycott-claude/badges/open-weights-endorsed.svg)](https://kongeskog.github.io/boycott-claude/) [![Built Without Claude](https://kongeskog.github.io/boycott-claude/badges/no-claude.svg)](https://kongeskog.github.io/boycott-claude/)

A small, hand-maintained [MacPorts](https://www.macports.org/) port overlay.

The overlay contains only ports that are not already available in the official
MacPorts ports tree, plus a few local variants. Ports that duplicate
the official tree were deliberately removed so that they cannot shadow newer
upstream versions.

## Usage

Clone the repository, index it once, and add it as a local (non-syncing) source:

```sh
git clone https://github.com/baud-9600/macports-mports.git ~/macports-mports
cd ~/macports-mports && portindex

echo "file://$HOME/macports-mports [nosync]" | sudo tee -a /opt/local/etc/macports/sources.conf
```

After editing a Portfile, regenerate the index:

```sh
cd ~/macports-mports && portindex
```

Then install ports as usual, for example:

```sh
sudo port install zensical
sudo port install snapclient
sudo port install typerelay-tui
sudo port install trelay
```

## Ports

| Port | Version | Description |
| --- | --- | --- |
| `audio/din` | 66.2 | DIN Is Noise sound synthesizer (CoreAudio, Tcl, SDL) |
| `audio/snapclient` | 0.35.0 | Snapcast multiroom audio client (CoreAudio, Avahi, SSL) |
| `editors/typerelay-tui` | 1.4.5 | TypeRelay snippet library terminal editor (TUI only) |
| `editors/trelay` | 0.2.0 | Portable TypeRelay CLI: expansion, daemon mode and protocol 6 sync |
| `net/actual-mcp-server` | 0.42.1 | MCP server for a self-hosted Actual Budget (read-only unless `--enable-write`) |
| `net/staan-mcp` | 1.0.1 | MCP server for Staan web search and grounded answers (stdio bundle) |
| `net/xpra` | 6.4.4 | Xpra CLI tools without GTK/GUI dependencies |
| `python/py-mdit-py-plugins` | 0.5.0 | Core plugins for markdown-it-py (Python 3.10–3.14) |
| `python/py-mcp-server-ssh` | 1.0.0 | SSH MCP server for remote command execution (Python 3.13) |
| `python/py-zeroconf` | 0.154.0 | Pure-Python mDNS/DNS-SD (subports for Python 3.11–3.14) |
| `python/py-zensical-ui` | 0.0.43 | Templates and browser assets for Zensical (Python 3.11–3.14) |
| `security/monkeysphere` | 0.44 | OpenPGP web of trust for SSH host/user keys |
| `security/spm` | 20230306 | POSIX-shell password manager using rage/age |
| `www/manpageblog` | 1.9 | Static site generator with a man-page layout |
| `www/manpageblog-mk` | 1.9 | Local variant of `manpageblog` with its own port name |
| `www/zensical` | 0.1.3 | Modern static site generator by the Material for MkDocs authors |
| `www/zensical-mk` | 0.1.3 | Local fork of `zensical` with rsync deployment |

## Notes

- **`zensical` uses Python 3.13.** `py-zensical-ui` is available for Python
  3.11–3.14, but the official `py-pymdown-extensions` package only exists for
  Python 3.13/3.14, so the default is 3.13.
- **`zensical` uses the stdlib `tomllib`.** Upstream imports the `tomli`
  backport even though it requires Python ≥ 3.11; MacPorts only ships a
  `py36-tomli` subport, so the port patches the import.
- **`staan-mcp` ships the stdio-only release bundle.** Upstream's Python
  package needs `mcp>=2.3`, while the official MacPorts `py-mcp` is 1.28.1 and
  `py-mcp-server-ssh` depends on it. The port installs the stdlib-only
  `staan-mcp-stdio.pyz` from the v1.0.1 release and wraps it with `python313`;
  HTTP transports and the OAuth gate are not included.
- **`py-zeroconf` requires Python ≥ 3.11** since version 0.154.0.
- **`py-mdit-py-plugins` duplicates the official 0.5.0 port.** The local copy
  only relaxes `flit_core >=3.4,<4` to `<5` so it builds with the `flit_core`
  currently installed by MacPorts.
- **`xpra` is pinned to 6.4.4.** Upstream 7.0 is available, but the port's
  build flags and `setup.py` patches target the 6.4.x tree.
- **`spm` has no tagged upstream releases.** The port fetches commit
  `b56ef81412ba` (last commit on `master`).
- **`monkeysphere` uses `gnupg2`** instead of the EOL `gnupg1` dependency.
- **`manpageblog-mk`** installs the same upstream script as `manpageblog`, but
  under the port name `manpageblog-mk`, so both variants can coexist.
- **`zensical-mk`** is a local fork of `zensical` 0.1.3 from
  `baud-9600/zensical` branch `mk` adding rsync deployment via the
  `project.deploy` table. It conflicts with `zensical` because both install
  the `zensical` command.
- **`typerelay-tui` tracks a date tag.** Upstream tags releases as
  `202611291` while the package reports version 1.4.5, and publishes no GitHub
  release entries. The port builds only the `typerelay-tui` binary from the
  Rust workspace; the desktop engine, panel and expansion service are not
  included.
- **`trelay` is an unofficial TypeRelay client.** It reads the same SQLite
  libraries and reuses the upstream AGPL storage and sync crates, pinned to tag
  `202611291`. The port fetches both tarballs and copies the upstream tree into
  `upstream/` before building. Global keyboard expansion is macOS/Windows only;
  BSD and Linux use `trelay filter`. The port also installs the macOS
  LaunchAgent template in `${prefix}/share/trelay`.
- Excluded duplicates of the official tree: `finance/pta`, `editors/vis`,
  `mail/neomutt`, `python/py-netifaces` (deprecated upstream, Python ≤ 3.11
  only) and `python/py-uvloop` (official port supports Python 3.13/3.14).

## Validation

All ports are checked with:

```sh
port lint --nitpick <port>
port checksum <port>
port livecheck <port>
```

Current status: `port lint --nitpick` reports **0 errors** for every port, and the
upstream tarball checksums were verified against the live URLs. The Cargo-based
Cargo-based ports report one *missing recommended checksum type* warning per
crate, because `cargo.crates` carries only the upstream sha256. They also warn
when a crate version equals `${version}` (`1.4.5` for `typerelay-tui`, `0.1.0`
for two crates in `trelay`). Both are expected for Rust ports.

## Related

- FreeBSD/poudriere overlay: <https://github.com/baud-9600/freebsd-mports>
