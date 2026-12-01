# Madis JSON

[English](README.md) | [简体中文](README.zh-CN.md)

Madis JSON is a cross-platform desktop viewer and analysis tool for large JSON files. Browse huge documents without loading them into memory, search precisely, compare versions side by side, and turn the result into the format you need.

Website: <https://madis.top>

## Download

- Get the latest installers from [GitHub Releases](https://github.com/MadisTop/madis-json/releases) or [Gitee Releases](https://gitee.com/Madis/madis-json/releases).
- Test builds are marked **Pre-release**. Verify the downloaded files with `SHA256SUMS.txt` before installing.
- Windows SmartScreen or macOS Gatekeeper may show a warning; confirm the download source, publisher, and checksum before allowing the install. The `.sig` files used by in-app updates are Minisign signatures, not platform code-signing certificates.

## Highlights

### Large files, opened on demand

- A byte-level scanner reads only the ranges it needs, with no artificial 4 GiB limit on 64-bit systems.
- The tree view uses virtual scrolling and loads children page by page (up to 512 items per page); the whole document never enters the UI as one in-memory tree.
- Open a file from your file manager, drag it in, use the file association, or paste JSON text, a path, or the file itself.

### Compare versions, not just values

- Compare 2–8 files in one aligned tree with synchronized expand, collapse, selection, and scrolling.
- Switch between **Show all** and **Differences only**; changed values get character-level red/green highlighting so the exact edit is obvious.
- Drag files into an empty baseline column or any comparison column, add several at once, and resize all columns together with the dividers or keyboard.

### Find exactly what matters

- Search keys and leaf values with navigation through the result list.
- Switch the search box to JSONPath mode for expressions such as `$.store.book[*].title`, `$..price`, and `$[?(@.price > 10)]`, then jump straight to a matching node.
- Inspect a leaf value with one right-click: timestamps, ISO dates, images, links, colors, Cron expressions, HTML, JWT, URL encoding, Base64, Unicode escapes, and nested JSON are recognized and can be copied decoded.

### Watch the fields you care about

- Pin an object or array as the watch root, enter `user.profile.name` or drag nodes from the tree, and follow your selection or lock a record to step through a list.
- Watched paths merge into a compact tree; objects and arrays load children only when expanded.
- Image and web URLs are previewed inline in the watch panel, with scripts, forms, and popups restricted.

### Bring messy data in, send clean data out

- Open YAML, TOML, XML, CSV/TSV, INI, properties, `.env`, Markdown tables, query strings, JSON Lines, and multi-document YAML; they are converted to JSON while preserving numeric precision.
- Smart paste extraction recognizes Java/Go/Python/TypeScript/Ruby/PHP/MongoDB object dumps, Maps, logs, code fences, JSONP, commented JSON, full-width punctuation, cURL, JWT, Protobuf text, and conservatively repaired incomplete JSON.
- Export the current document to 22 formats: YAML, TOML, XML, CSV/TSV, INI, properties, Markdown, TypeScript, Java, Go, Python, Rust, C#, Kotlin, Swift, Dart, PHP, SQL, Protobuf, GraphQL, and JSON Schema, with live preview and copy/save.
- Export masking is on by default, covering phone numbers, IDs, emails, bank cards, IP addresses, license plates, social credit codes, passports, database URLs, and custom keys; it uses equal-length redaction and reports hit counts.

### Comfortable to use every day

- Chinese and English in one installer, following the system language or switched instantly from **View → Language**.
- Light, dark, and system themes; keyboard shortcuts for opening, search, comparison panes, watches, and window pinning.
- Windows, macOS, and Linux. Installed builds receive verified silent updates; portable builds show a manual-update notice.

## Get started in seconds

1. Open a JSON or supported text file, or paste/drag content into the window.
2. Press `Alt+C` (or use the `+` button) to add a comparison column; drop in another file to see the shared difference tree.
3. Press `Ctrl+F` to search; toggle JSONPath mode for path-based queries.
4. Press `Ctrl+W` to open the watch panel and add properties such as `id,name,orders.0.price`.
5. Use **File → Export as other format** to preview, mask, and convert the document.

On macOS, use `Cmd` instead of `Ctrl` and `Option` instead of `Alt`.

## Downloads by platform

| Platform | Packages |
| --- | --- |
| Windows x64 | NSIS `.exe`, `.msi` |
| Linux x64 | `.AppImage`, `.deb`, `.rpm` |
| macOS Intel | `.dmg` |
| macOS Apple Silicon | `.dmg` |

## Installation and data, at a glance

- New Windows NSIS/MSI installs use `%LOCALAPPDATA%\Programs\Madis\JSON`; installed data lives in `%LOCALAPPDATA%\Madis\JSON` on Windows, `~/Library/Application Support/Madis/JSON` on macOS, or `~/.local/share/Madis/JSON` on Linux. `Data` holds persistent content, `State/version-policy` holds signed policy and trusted-time state, and `Cache/paste` holds temporary pasted JSON. Your original files stay where they are.
- On Windows and Linux, pass `--portable` or place a `portable.json` containing exactly `{"version":1}` beside the executable. Data then lives in a `Data` folder next to the program, and updates are manual. macOS does not support portable mode: its `WKWebView` profile is system-managed.
- A normal uninstall keeps your data; uninstall before switching between NSIS and MSI.

## Version support

Official builds stay usable while they are the latest release. After a newer version ships, an older version has at most one more calendar month, and never beyond one year from its own release; a verified policy can be used offline for up to 14 days. Expired or revoked builds must be updated.

## Privacy note

Visible network links in the watch panel are fetched automatically and reveal standard request information such as your IP address to the destination. Web previews restrict scripts, forms, popups, and same-origin access; some sites refuse to be embedded.

## Feedback

Please report installation or usage problems through this repository's Issues page. Do not include private JSON data in issue attachments or screenshots.
