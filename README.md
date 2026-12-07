# FileDermaga

**FileDermaga** is a fast, native file transfer client for **FTP, FTPS, SFTP, WebDAV and Amazon S3 compatible storage**, written in Rust. It comes as a desktop app with a classic two‑pane layout and as a scriptable command line tool.

*Dermaga* is Indonesian for *pier* — the place where cargo moves between land and ship. FileDermaga does the same for your files: between your computer, your servers and your buckets.

![FileDermaga main window](docs/screenshot.png)

## Features

**Protocols**
- FTP with automatic TLS upgrade, explicit FTPS (`AUTH TLS`) and implicit FTPS (port 990)
- SFTP (SSH): password, keyboard-interactive, key file (OpenSSH, PEM or PuTTY `.ppk`, passphrase prompted when needed) or ssh-agent login; host keys verified against `~/.ssh/known_hosts`
- WebDAV over HTTPS or HTTP with Basic or Digest authentication: Nextcloud, ownCloud, Synology, Apache/nginx WebDAV and others
- Amazon S3 and S3‑compatible services: Backblaze B2, Cloudflare R2, Wasabi, DigitalOcean Spaces, MinIO, …
- Understands the directory listing formats of a wide range of servers: Unix, Windows/IIS, MLSD, EPLF, OpenVMS, IBM i, z/OS, z/VM, OS/2, VxWorks, HP NonStop and more

**Desktop app**
- Local and remote panes, each with a directory tree and a sortable file list
- Drag & drop, double‑click to transfer, context menus and keyboard shortcuts
- Transfer queue with *Queued*, *Failed* and *Successful* tabs, progress and speed; cancel or retry single transfers or all at once
- Recursive folder transfers and multi‑file selections, also for folders with many thousands of files
- When a target exists: ask, overwrite, overwrite if newer / if size differs, **resume**, rename or skip (separately for downloads and uploads)
- Resume interrupted transfers (downloads on all protocols; uploads over FTP and SFTP), global speed limits, optional preservation of modification times
- Message log with the full protocol conversation
- Search the files of the current folder, Home button for your local home folder
- Site Manager with a **Test connection** button, a quick‑connect dropdown in the toolbar and import/export of site lists
- Passwords and S3 secret keys are stored in the **system keyring** (GNOME Keyring / Secret Service), never in plain text files
- S3 extras: create buckets, choose storage class and server‑side encryption, generate pre‑signed download links
- Light and dark theme

**Command line**
- `ls`, `get`, `put` (recursive), `mkdir`, `rm`, `rmdir`, `mv`, `chmod`, pre‑signed `url`
- Parallel multipart uploads to S3, progress output, sensible exit codes for scripting

## Installation

### Ubuntu / Debian (.deb)

Download `file-dermaga_<version>_amd64.deb` from the [Releases](https://github.com/aamsur/file-dermaga/releases) page and install it:

```bash
sudo apt install ./file-dermaga_*_amd64.deb
```

Requires **Ubuntu 22.04 or newer** (x86_64). The package installs:

| Path | What |
|---|---|
| `/usr/bin/file-dermaga-gui` | desktop app (also in your application menu as *FileDermaga*) |
| `/usr/bin/file-dermaga` | command line tool |

### From source

```bash
# Build dependencies (Ubuntu 22.04+)
sudo apt install build-essential pkg-config libssl-dev libdbus-1-dev \
  libwebkit2gtk-4.1-dev libgtk-3-dev libsoup-3.0-dev librsvg2-dev

git clone https://github.com/aamsur/file-dermaga.git
cd file-dermaga
cargo build --release -p file-dermaga-cli
cargo build --release -p file-dermaga-gui --features custom-protocol

./target/release/file-dermaga-gui      # desktop app
./target/release/file-dermaga --help   # command line tool
```

A Rust toolchain ≥ 1.85 is required ([rustup.rs](https://rustup.rs)).

## Using the desktop app

- **Quickconnect:** type a host such as `ftp.example.com`, `ftpes://…`, `ftps://…`, `sftp://server.example.com` or `davs://cloud.example.com/remote.php/dav/files/alice`, plus user name, password and port.
- **SFTP:** the first connection to a server shows its host key fingerprint; once trusted it is stored in `~/.ssh/known_hosts`, and a changed key is refused. Without a password, FileDermaga tries the key file from the Site Manager, the ssh-agent and the default keys in `~/.ssh`.
- **Site Manager** (`Ctrl+S`): save connections, then pick them from the **▾** next to the Site Manager button. Use **Test connection** to check host, TLS, login and the start directory before saving. Tick *Save password / secret key* to keep the secret in the system keyring.
- **Import / export sites** (Site Manager → *Import…* / *Export…*): import a FileDermaga site list or the Site Manager XML exported by other FTP clients (the format is detected automatically; sites already in the list are not added twice, unsupported protocols are listed with the reason). Export writes all sites either as a FileDermaga site list or as Site Manager XML for other FTP clients. Passwords are only included when you tick the option; such a file is created readable by you only, but the passwords in it are not encrypted.
- **S3:** choose protocol *S3* in the Site Manager and pick a provider preset (or leave the endpoint empty for AWS). Keys can also come from `~/.aws` profiles or the standard `AWS_*` environment variables.
- **Transfers:** double‑click a file, drag files between the panes, or use the context menu. Folders are transferred recursively. The toolbar button *Cancel all transfers* stops the whole queue; right‑click the queue to retry all failed transfers or clear finished ones.
- **Transfer settings** (menu *Transfer*): what to do when a file already exists, preserving timestamps, speed limits and the number of simultaneous transfers. With *Ask*, a dialog shows both files and lets you apply the choice to the rest of the session.
- **SFTP extras:** one-time codes and other keyboard-interactive questions are asked in a dialog; host keys can be trusted for the current session only; dropped idle connections reconnect automatically.

| Shortcut | Action |
|---|---|
| `F5` | Refresh |
| `F2` | Rename |
| `Del` | Delete |
| `Backspace` | Parent directory |
| `Alt+Home` | Local home folder |
| `Enter` | Open folder / transfer file |
| `Ctrl+A` | Select all |
| `Ctrl+F` | Search the files in the current folder (`Esc` closes, `Enter` jumps to the results) |
| `Ctrl+H` | Show/hide hidden files |
| `Ctrl+S` | Site Manager |
| `Ctrl+D` / `Ctrl+R` | Disconnect / reconnect |

## Using the command line

```bash
# FTP / FTPS
file-dermaga ls -l ftp://user@ftp.example.com/public_html      # asks for the password
file-dermaga put -r ./site ftpes://user@ftp.example.com/www/   # explicit TLS required
file-dermaga get ftps://user@ftp.example.com/backup.tar.gz     # implicit TLS (port 990)

# SFTP
file-dermaga ls -l sftp://user@server.example.com/var/www       # ssh-agent / ~/.ssh keys, else asks for the password
file-dermaga -i ~/.ssh/deploy_key put -r ./site sftp://deploy@server.example.com/var/www/
file-dermaga --accept-new-host-key ls sftp://user@new-server.example.com/   # first connection to a new host

# WebDAV
file-dermaga ls -l davs://alice@cloud.example.com/remote.php/dav/files/alice/
file-dermaga put report.pdf davs://alice@cloud.example.com/remote.php/dav/files/alice/Documents/

# Amazon S3
file-dermaga ls s3://                                          # list buckets
file-dermaga put --storage-class STANDARD_IA --sse AES256 report.pdf s3://my-bucket/reports/
file-dermaga url --expires 3600 s3://my-bucket/reports/report.pdf

# S3-compatible services
file-dermaga --endpoint https://s3.us-west-000.backblazeb2.com ls s3://my-bucket
file-dermaga --endpoint http://localhost:9000 --path-style ls s3://
```

| URL | Meaning |
|---|---|
| `ftp://[user[:pass]@]host[:port]/path` | FTP, upgraded to TLS when the server offers it (`--plain` to disable) |
| `ftpes://user@host/path` | FTP with explicit TLS required |
| `ftps://user@host/path` | FTP with implicit TLS (port 990) |
| `sftp://[user[:pass]@]host[:port]/path` | SFTP over SSH (port 22) |
| `davs://[user@]host[:port]/path` | WebDAV over HTTPS (`dav://` for plain HTTP) |
| `s3://bucket/key` | S3 bucket and key (`s3://` alone lists buckets) |

Transfer options: `--if-exists overwrite|newer|size|size-or-newer|resume|skip`, `-c/--continue` (resume), `--limit-rate <KiB/s>`, `-p/--preserve-time`, and `mv -f` to replace an existing target.

Useful options: `-k/--insecure` (accept self‑signed certificates), `-v/--verbose` (protocol log), `--password` or `FILE_DERMAGA_PASSWORD`, for SFTP `-i/--key`, `--key-passphrase` (`FILE_DERMAGA_KEY_PASSPHRASE`) and `--accept-new-host-key`, and for S3 `--endpoint`/`FILE_DERMAGA_S3_ENDPOINT`, `--region`, `--profile`, `--path-style`, `--storage-class`, `--sse`, `--part-size`, `--concurrency`. Run `file-dermaga --help` for everything.

## Security notes

- SFTP host keys are verified against `~/.ssh/known_hosts` like OpenSSH: unknown hosts need explicit confirmation, changed keys are always refused.
- TLS certificates are verified against the Mozilla root store. Accepting an untrusted certificate is an explicit choice (`-k` on the command line, a confirmation dialog in the app).
- With plain `ftp://`, FileDermaga upgrades to TLS whenever the server supports it and warns when the connection stays unencrypted.
- Saved passwords and secret keys live in the operating system keyring. The site list (`~/.config/app.file-dermaga.client/sites.json`) never contains secrets.

## Development

```
crates/
  file-dermaga-core      timestamps, directory entries, listing parser (see SPEC.md)
  file-dermaga-ftp       async FTP/FTPS client (tokio + rustls)
  file-dermaga-s3        S3 backend (AWS SDK)
  file-dermaga-sftp      SFTP client (russh)
  file-dermaga-webdav    WebDAV client (reqwest)
  file-dermaga-transfer  backend-neutral operations and recursive transfers
  file-dermaga-cli       `file-dermaga` command line tool
  file-dermaga-gui       desktop app (Tauri 2, plain HTML/CSS/JS front end)
packaging/               desktop entry and license-notice config for the .deb
tools/                   local test servers
```

```bash
cargo test --workspace                 # unit and integration tests
cargo clippy --workspace --all-targets
tools/test-servers.sh start            # local FTP/FTPS/SFTP/WebDAV/S3 servers in Docker for manual testing
tools/test-servers.sh stop
```

`tools/test-servers.sh` starts the following on `127.0.0.1`, all with user `test` / password `test123`:

| Service | Address |
|---|---|
| FTPS (explicit TLS required) | port 2121 |
| FTP (plain) | port 2122 |
| SFTP (password or the generated key `~/.cache/file-dermaga-test-servers/id_ed25519`) | port 2222 |
| SFTP, keyboard-interactive only (like servers with one-time codes) | port 2223 |
| WebDAV, Basic auth | `http://127.0.0.1:8088/dav/`, `https://127.0.0.1:8443/dav/` |
| WebDAV, Digest auth only | `http://127.0.0.1:8089/dav/` |
| S3 emulator (any access/secret key) | `http://127.0.0.1:9100` |

Services whose port is already in use are skipped.

### Releasing

Publishing a GitHub Release with a tag like `v0.2.0` runs [`.github/workflows/release.yml`](.github/workflows/release.yml): it runs the tests on Ubuntu 22.04, builds the `.deb` and attaches it to the release. Bump `version` in `Cargo.toml` and `crates/file-dermaga-gui/tauri.conf.json` first.

To build the package locally:

```bash
cargo install cargo-deb
cargo install cargo-about --features cli
cargo build --release -p file-dermaga-cli
cargo build --release -p file-dermaga-gui --features custom-protocol
cargo about generate -c packaging/about.toml packaging/about.hbs -o target/release/THIRD-PARTY-LICENSES.html
cargo deb -p file-dermaga-gui --no-build
```

## Roadmap

- Multiple connections in tabs
- Folder comparison and synchronisation
- Packages for other distributions, macOS and Windows

## License

FileDermaga is licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE))
- MIT license ([LICENSE-MIT](LICENSE-MIT))

at your option. The licenses of all bundled third‑party components are generated at release time and installed with the package as `/usr/share/doc/file-dermaga/THIRD-PARTY-LICENSES.html`.

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you, as defined in the Apache‑2.0 license, shall be dual licensed as above, without any additional terms or conditions.
