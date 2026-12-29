<p align="center"><img src=".github/header.svg" alt="blood-libs: Standalone MIT packages for Blood" width="100%"></p>

<h1 align="center">blood-libs</h1>

<p align="center">
  <strong>35 standalone libraries and 1 terminal editor for the <a href="https://github.com/anomalyco/blood">Blood</a> programming language.</strong><br>
  Extracted into independent MIT-licensed packages while building <a href="https://github.com/msalexms/ams-term-blood">ams-term (Blood)</a>.
</p>

<p align="center">
  <img alt="Blood 0.0.26, 0.0.23, 0.0.19" src="https://img.shields.io/badge/Blood-0.0.26%20%7C%200.0.23%20%7C%200.0.19-dc1f3a">
  <img alt="Packages: 36" src="https://img.shields.io/badge/packages-36-dc1f3a">
  <img alt="Platforms: Windows | Linux" src="https://img.shields.io/badge/platforms-Windows%20%7C%20Linux-grey">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-grey"></a>
</p>

<p align="center">
  <a href="#networking-ssh--remote-protocols">Networking</a> ·
  <a href="#ai-agents--mcp">AI &amp; MCP</a> ·
  <a href="#os-processes--security">OS &amp; Security</a> ·
  <a href="#desktop-windows--ui">Desktop &amp; UI</a> ·
  <a href="#text-editing-logs--markdown">Text &amp; Logs</a> ·
  <a href="#images-media--pdf">Images &amp; Media</a> ·
  <a href="#terminal--tui-building-blocks">Terminal &amp; TUI</a> ·
  <a href="#standalone-app--ams-term-ecosystem">Apps &amp; Ecosystem</a>
</p>

---

> [!NOTE]
> Every package has a release for **Blood 0.0.26** (the latest one), another for **Blood 0.0.23** and another for **Blood 0.0.19**; the title of each release says which. Blood is pre-alpha — expect APIs to evolve alongside the language. Neither [`blood-ssh`](https://github.com/msalexms/blood-ssh) nor the cryptography in Blood's standard library has been audited yet, so exercise caution before relying on them for critical servers.

## Design Principles

- **Sans-IO by default** — Protocols, parsers, decoders, and state machines stay pure and dependency-free wherever practical; your app supplies sockets, files, and clocks.
- **Single-loop / non-blocking** — Built for GUIs and TUIs without forcing background threads onto callers; I/O, rendering, and child processes advance via polling/stepping.
- **Minimal, explicit FFI** — Pure Blood whenever possible. Where native integration is required (Win32, DWM, COM, XCB), foreign symbols and link libraries are declared explicitly in each `package.blood`.

---

## Networking, SSH & Remote Protocols

| Package | Description | Platforms | Design |
| :--- | :--- | :--- | :--- |
| [blood-ssh](https://github.com/msalexms/blood-ssh) | SSH v2 client written from the RFCs (Curve25519/ECDH/DH, Ed25519/ECDSA/RSA-SHA2, ChaCha20-Poly1305/AES-GCM/CTR, strict KEX, `known_hosts`, tunnels, jump hosts, agent &amp; X11 forwarding). *(Unaudited crypto)* | Linux, Windows | Pure Blood · sans-IO |
| [blood-sftp](https://github.com/msalexms/blood-sftp) | SFTP v3 client and server over any stream (`blood-ssh` or system OpenSSH), with non-blocking pipelined transfers, folder `Batch` ops with progress/cancel, bidirectional `sync`, and OpenSSH extensions. | Linux, Windows | Pure Blood · optional OpenSSH FFI |
| [blood-tunnel](https://github.com/msalexms/blood-tunnel) | Parses SSH `-L`, `-R`, and `-D` rules (including short forms like `8080:db.lan:5432` and Unix sockets), builds safe OpenSSH arguments, and counts active local-forward connections. | Linux, Windows | Pure Blood · FFI (count) |

## AI Agents & MCP

| Package | Description | Platforms | Design |
| :--- | :--- | :--- | :--- |
| [blood-mcp](https://github.com/msalexms/blood-mcp) | Model Context Protocol (MCP) server library written from the specification (up to `2026-07-28`), over stdio and Streamable HTTP (`http_answer`), with tools, resources, prompts, completions, subscriptions, elicitation/sampling, and client config generators (Claude Code, OpenCode, Cursor). | Linux, Windows | Pure Blood · zero deps |
| [blood-agent](https://github.com/msalexms/blood-agent) | Non-blocking loopback HTTP (`127.0.0.1`) API letting AI tools list, open/close, read, and drive an app's terminals (`Exec`, `Wait`, `Job`), with bearer token, permission modes (`Full`, `Read Only`, `Paused`), and browser-origin blocking. | Linux, Windows | Pure Blood · non-blocking |

## OS, Processes & Security

| Package | Description | Platforms | Design |
| :--- | :--- | :--- | :--- |
| [blood-credentials](https://github.com/msalexms/blood-credentials) | System keyring storage (`set`, `get`, `delete`) backed by Windows Credential Manager and Linux Secret Service over D-Bus (implemented in Blood with encrypted transport). Compatible with Rust's `keyring` crate naming. | Linux, Windows | Pure Blood (Linux) · Win32 FFI |
| [blood-childproc](https://github.com/msalexms/blood-childproc) | Non-blocking piped child processes for single-loop apps (no threads, no shell/PATH search, no console window on Windows), with full process-tree termination (Job Object / process group). | Linux, Windows | OS FFI · non-blocking |
| [blood-elevate](https://github.com/msalexms/blood-elevate) | Windows UAC elevation launching a privileged helper connected over a private, non-blocking, framed named pipe (up to 1 MiB frames) restricted to the spawned process. | Windows | Win32 FFI · non-blocking |
| [blood-winshells](https://github.com/msalexms/blood-winshells) | Discovers installed shells and default shell on Windows (PowerShell 7, Windows PowerShell, CMD, Git Bash without confusing WSL's `bash.exe`, WSL distros) and Linux (`$SHELL`, `/etc/shells`). | Linux, Windows | Pure Blood · zero deps |
| [blood-backup](https://github.com/msalexms/blood-backup) | Atomic daily backups of app config files with date-based retention, automatic secret blanking, and safe `.before-restore` rollback. | Linux, Windows | Pure Blood · zero deps |
| [blood-update](https://github.com/msalexms/blood-update) | GitHub Releases update checker: validates owner/repo, parses release JSON, compares semver (up to 4 parts), skips drafts/pre-releases, picks assets by suffix, and enforces `https://github.com/` URLs. | Linux, Windows | Pure Blood · sans-IO |

## Desktop, Windows & UI

*Native desktop integration beyond what Blood's `ui` toolkit offers — usable in any GUI app. Each README says what `ui` already does by itself since 0.0.26.*

| Package | Description | Platforms | Design |
| :--- | :--- | :--- | :--- |
| [blood-frameless](https://github.com/msalexms/blood-frameless) | Removes the system title bar for custom-drawn chrome while keeping shadows, resize edges, window snapping, double-click maximize, and native animations. | Windows, Linux (X11) | Win32 / XCB FFI |
| [blood-clicks](https://github.com/msalexms/blood-clicks) | Captures right, middle, and side mouse clicks (with Shift/Ctrl modifiers) on windows whose toolkit doesn't report them all (Blood's `ui` leaves out the side ones). | Windows, Linux (X11) | Win32 / XCB FFI |
| [blood-frost](https://github.com/msalexms/blood-frost) | Windows 11 DWM backdrop effects behind translucent windows: Acrylic, Mica, dark/light mode, and rounded corners at zero idle CPU cost. | Windows 11 | Win32 DWM FFI |
| [blood-filedrop](https://github.com/msalexms/blood-filedrop) | Receives file and folder drag-and-drop events from Windows Explorer on any `HWND` with exact drop coordinates (no-op on other OSes). | Windows | Win32 FFI |
| [blood-icons](https://github.com/msalexms/blood-icons) | 43 vector icons in two styles (`Signal` &amp; `Soft`) plus filename matching for 18 file types; outputs 24×24 geometry/points for custom painters or SVG strings. | Linux, Windows | Pure Blood · sans-IO |
| [blood-backdrop](https://github.com/msalexms/blood-backdrop) | Still or drifting lava-lamp ambient glow backdrops: 8 presets, seeded random palettes, compact one-line config format, and grid color evaluation. | Linux, Windows | Pure Blood · sans-IO |

## Text, Editing, Logs & Markdown

| Package | Description | Platforms | Design |
| :--- | :--- | :--- | :--- |
| [blood-editor](https://github.com/msalexms/blood-editor) | Headless code editor core: UTF-8-safe buffer, cursor &amp; selection, auto-indent, comment toggling, line operations, word-grouped undo/redo, find/replace, bracket matching, and transparent CRLF preservation. | Linux, Windows | Pure Blood · sans-IO |
| [blood-highlight](https://github.com/msalexms/blood-highlight) | Stateful line-by-line syntax highlighting for 20+ languages (Rust, Blood, Python, JS/TS, Go, C/C++, Java/C#/Kotlin, SQL, JSON, TOML, YAML, Dockerfile, Makefile, Nginx, logs…) with filename/shebang/content detection. | Linux, Windows | Pure Blood · sans-IO |
| [blood-textcodec](https://github.com/msalexms/blood-textcodec) | WHATWG Encoding Standard detection, streaming decoding, and re-encoding across UTF-8, UTF-16, and 21 legacy encodings in 82 KB of packed tables, with exact line/column error reporting. | Linux, Windows | Pure Blood · sans-IO |
| [blood-filesearch](https://github.com/msalexms/blood-filesearch) | Forward/backward search and multi-term line filtering (`ERROR \| WARN`) over huge files in 4 MB chunks, including matches spanning chunk boundaries. | Linux, Windows | Pure Blood · sans-IO |
| [blood-logtime](https://github.com/msalexms/blood-logtime) | Binary search by timestamp over huge log files without loading or indexing them; parses common date/time formats and skips untimestamped stack traces. | Linux, Windows | Pure Blood · sans-IO |
| [blood-mdblocks](https://github.com/msalexms/blood-mdblocks) | Flattens Markdown (on Blood's `md`) into a flat block list for virtual scrolling: headings, tables, code, images, front matter, footnotes, GitHub alerts, `$math$`, `<details>`, `<kbd>`, heading IDs, and `toggle_task`. | Linux, Windows | Pure Blood · sans-IO |

## Images, Media & PDF

| Package | Description | Platforms | Design |
| :--- | :--- | :--- | :--- |
| [blood-tiff](https://github.com/msalexms/blood-tiff) | TIFF 6.0 and BigTIFF decoder to 8-bit RGBA: PackBits, LZW, Deflate, Zstandard, JPEG, and CCITT fax (Modified Huffman, Group 3/4); 1–32 bit ints &amp; 16/32/64-bit floats; grey/RGB/palette/YCbCr/CMYK/Lab; strips, tiles, multi-page, all 8 orientations, and pixel cap. | Linux, Windows | Pure Blood · sans-IO |
| [blood-ico](https://github.com/msalexms/blood-ico) | Windows `.ico` and `.cur` decoder to 8-bit RGBA: 1–32 bit bitmaps (with mask or alpha) and embedded PNG entries, cursor hotspots, and `best()` size selection. | Linux, Windows | Pure Blood · sans-IO |
| [blood-mediaplay](https://github.com/msalexms/blood-mediaplay) | Audio and video playback via Windows Media Foundation (`IMFMediaEngine`) directly from Blood with no C: synced audio, 8-bit RGBA video frames, play/pause/seek/volume/loop, and non-blocking `poll`. | Windows 10/11 | Win32 COM FFI · no C |
| [blood-winpdf](https://github.com/msalexms/blood-winpdf) | Renders PDF pages to 8-bit RGBA pictures using Windows' built-in `Windows.Data.Pdf` engine with no C: non-blocking background rendering, password-protected PDFs, and stale-page cancellation on fast scroll. | Windows 10/11 | Win32 COM FFI · no C |

## Terminal & TUI Building Blocks

| Package | Description | Platforms | Design |
| :--- | :--- | :--- | :--- |
| [blood-console](https://github.com/msalexms/blood-console) | Terminal raw mode, window size, TTY/pipe detection, and timed non-blocking UTF-8/VT key reads for TUIs and interactive CLIs. | Linux, Windows | OS FFI · zero deps |
| [blood-termstream](https://github.com/msalexms/blood-termstream) | Terminal byte-stream toolkit: `strip_ansi`, bounded incremental UTF-8-safe `OutputRing`, OSC 52 `ClipboardReader`, `EchoFilter`, and `whole_lines`. | Linux, Windows | Pure Blood · sans-IO |
| [blood-autosuggest](https://github.com/msalexms/blood-autosuggest) | Emulator-side command autosuggestions from `vt` snapshots (works over SSH and in any shell with no remote setup), per-host/shell history, and secret filtering. | Linux, Windows | Pure Blood · sans-IO |
| [blood-cmdblocks](https://github.com/msalexms/blood-cmdblocks) | Screen-level command/output boundary detection (works over SSH without shell hooks) for block spacing, syntax coloring of `cat`/`bat`/`head`/`tail`/`Get-Content` output, and automatic JSON/log highlighting. | Linux, Windows | Pure Blood · sans-IO |
| [blood-sessionwatch](https://github.com/msalexms/blood-sessionwatch) | Pure state machine (no clock, no I/O) for long-command completion alerts and SSH reconnect backoff, distinguishing clean exits from dropped connections. | Linux, Windows | Pure Blood · sans-IO |
| [blood-snippets](https://github.com/msalexms/blood-snippets) | Parameterized `{{name:default}}` command templates (preserving Go templates like Docker's `{{.Names}}`) and a non-destructive TOML snippet store. | Linux, Windows | Pure Blood · sans-IO |

## Standalone App & `ams-term` Ecosystem

| Package | Description | Platforms | Design |
| :--- | :--- | :--- | :--- |
| [blood-edit](https://github.com/msalexms/blood-edit) | Standalone and embeddable full-screen terminal text editor built on `console`, `editor`, `highlight`, `logtime`, `textcodec`, and `filesearch`: chunked editing for &gt;10 MB files, live log tailing, multi-log time sync, CSV/TSV table view, JSON formatting, and mirror/view mode. | Linux, Windows | Standalone CLI / TUI |
| [blood-sessions](https://github.com/msalexms/blood-sessions) | Saved SSH session store with a full OpenSSH `~/.ssh/config` parser (`Include`, `Host`, `Match`), MobaXterm bookmark importer, jump hosts, non-destructive `sessions.toml` editing, and safe `ssh` arg building. | Linux, Windows | Pure Blood · optional Fs |
| [blood-settings](https://github.com/msalexms/blood-settings) | Fault-tolerant parser for `ams-term`'s `settings.toml`, plus **21 complete terminal color themes** as data (background, foreground, accent, 16 ANSI colors, and xterm 256-color lookup). | Linux, Windows | Pure Blood · sans-IO |

---

## Quick Start

Add any package to your `package.blood` (pinning the latest release tag, or with Blood 0.0.23 or 0.0.19 the one titled for it):

```blood
deps: [
    Dep { name: "highlight", source: .Git { url: "https://github.com/msalexms/blood-highlight", tag: "v0.1.3" } }
]
```

Then run:

```sh
blood pkg lock
```

Packages that interact with the OS declare their required capabilities (`caps: [...]`) and/or `allow_ffi: true` (plus `allow_callbacks: [...]` where applicable). Windows COM packages (`blood-mediaplay`, `blood-winpdf`) call through pointers, which Blood only allows to packages of your own workspace: they can't be `.Git` dependencies, so clone them beside your program and provide their system layer inside `std.Unsafe`. Check each repository's README for exact `Dep` snippets and examples.

## Built With These Libraries

These packages were extracted while porting [ams-term](https://github.com/msalexms/ams-term) (originally written in Rust) to Blood as **[ams-term (Blood)](https://github.com/msalexms/ams-term-blood)** — a native terminal, SSH/SFTP manager, log viewer, editor, and MCP workspace for Windows and Linux.

## License

All repositories listed above and this catalog are released under the [MIT License](LICENSE).
