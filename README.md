# NAPM-Repo

[![License: WTFPL](https://img.shields.io/badge/License-WTFPL-brightgreen.svg)](LICENSE)
[![Packages](https://img.shields.io/badge/Packages-40%2B-blue.svg)]()

Package repository for **[NAPM](https://github.com/vaccreate/NAPM-Project)** — Native Android Package Manager.

Every package is a `.tar.gz` archive stored in `packages/`, downloaded by `napm install <pkg>` from:

    https://raw.githubusercontent.com/vaccreate/NAPM-Repo-sha1/main/packages/<pkg>.tar.gz

## Available packages

| Package | Description |
|---------|-------------|
| `2048` | Terminal 2048 game |
| `7zz` | 7-Zip archiver (static) |
| `bash` | GNU Bash (static) |
| `bat` | `cat` with syntax highlighting |
| `btop` | Resource monitor |
| `busybox` | BusyBox multi-call binary |
| `cmatrix` | Matrix-style terminal animation |
| `cmus` | Console music player (with AAudio output) |
| `curl` | HTTP client (static, TLS, HTTP/2, HTTP/3) |
| `darkhttpd` | Lightweight HTTP server |
| `dog` | DNS lookup tool |
| `dust` | `du` replacement |
| `eza` | `ls` replacement |
| `fastfetch` | System information tool |
| `fd` | `find` replacement |
| `git` | Git (static) |
| `gdb` | GNU Debugger |
| `gping` | Ping with a graph |
| `htop` | Interactive process viewer |
| `jq` | JSON processor |
| `ltrace` | Library call tracer |
| `nano` | Text editor |
| `ncat` | Networking utility (from nmap) |
| `ngrep` | Network grep |
| `nmon` | System monitor |
| `openssl` | OpenSSL CLI |
| `procs` | `ps` replacement |
| `rg` | ripgrep |
| `rsync` | File synchronization |
| `socat` | Multipurpose relay |
| `sqlite3` | SQLite CLI |
| `strace` | System call tracer |
| `stunnel` | TLS tunnel |
| `tcpdump` | Packet capture |
| `tmux` | Terminal multiplexer |
| `tree` | Directory tree viewer |
| `tshark` | Wireshark CLI (includes `dumpcap`) |
| `vim` | Text editor |
| `wget2` | HTTP downloader |
| `xxd` | Hex dump |
| `xz` | XZ compression |
| `zip` | ZIP archiver |
| `zsh` | Z shell |
| `zstd` | Zstandard compression |

## Installing packages

    napm install <pkg>
    napm launch <pkg> [args...]

## Package structure

Each `.tar.gz` must contain:

    <pkg>/
    └── bin/
        └── <executable>

Optional directories:

    <pkg>/
    ├── bin/     # executables (required)
    ├── lib/     # shared libraries
    ├── etc/     # config files, terminfo
    └── share/   # data files

`napm install` extracts the archive to `/data/local/tmp/napm/<pkg>/` and symlinks `bin/*` into `/data/local/tmp/napm/bin/`.

## Adding a package

1. Build or obtain a native **ARM64** binary (Android NDK / Bionic).
2. Pack it:

    mkdir -p <pkg>/bin
    cp <binary> <pkg>/bin/<pkg>
    chmod +x <pkg>/bin/<pkg>
    tar -czf packages/<pkg>.tar.gz <pkg>/

3. Commit and push `packages/<pkg>.tar.gz`.

### Requirements

- Binary must be **ARM64 (aarch64)**
- Must run on **Android Bionic** (not glibc)
- Prefer **static linking** or only `libc.so` dependencies
- Packages with extra libraries must include `lib/` and be launched with `LD_LIBRARY_PATH` if needed

## Notes on specific packages

- `cmus` — requires `CMUS_LIB_DIR=<pkg_dir>/lib` and `CMUS_HOME=<pkg_dir>/config` when launching.
- `tmux`, `vim` — may require `TERMINFO` pointing to a valid terminfo database.
- `tshark` — capture requires root and writing to a directory allowed by SELinux (`/data/local/tmp/napm/tshark/` works, `/sdcard` does not).

## License

[WTFPL](LICENSE) — do what the fuck you want to.
