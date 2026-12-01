# agrep

[![Release](https://img.shields.io/github/v/release/MohamedElashri/agrep?color=0284c7&label=release)](https://github.com/MohamedElashri/agrep/releases)
[![CI](https://github.com/MohamedElashri/agrep/actions/workflows/ci.yml/badge.svg)](https://github.com/MohamedElashri/agrep/actions/workflows/ci.yml)
[![Go Reference](https://pkg.go.dev/badge/github.com/MohamedElashri/agrep.svg)](https://pkg.go.dev/github.com/MohamedElashri/agrep)
[![Docs](https://img.shields.io/badge/Docs-Website-0284c7)](https://mohamedelashri.github.io/agrep/docs/)
[![Playground](https://img.shields.io/badge/Playground-Live%20Demo-10b981?logo=webassembly&logoColor=white)](https://mohamedelashri.github.io/agrep/playground/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

`agrep` is grep for Arabic-script text. It matches across spelling variants, diacritics (*tashkil*), letter forms, consonant skeletons (*rasm*), and transliterated queries, and prints the original line with the byte offsets of each match.

```sh
# Matches across diacritics, alef forms, and ta-marbuta:
agrep 'مدرسه' book.txt                         # matches مَدْرَسَة and مدرسة
agrep -r -n --include '*.txt' 'كتاب' books/    # recursive search with line numbers
agrep --translit=buckwalter 'ktAb' corpus.txt  # Latin keyboard query → كتاب
agrep --json 'احمد' people.txt                 # JSON Lines with exact byte spans
```

With no path, `agrep` reads standard input. Pass `-` as a path argument to mix standard input with files. Exit status follows standard grep conventions: `0` for match, `1` for no match, and `2` for an error.

## Install

### Quick Install (macOS, Linux, BSD)

The install script downloads the latest release binary:

```sh
curl -fsSL https://raw.githubusercontent.com/MohamedElashri/agrep/main/scripts/install.sh | bash
```

To install somewhere else, such as `~/.local/bin`:

```sh
curl -fsSL https://raw.githubusercontent.com/MohamedElashri/agrep/main/scripts/install.sh | BINDIR=~/.local/bin bash
```

To install a specific release:

```sh
curl -fsSL https://raw.githubusercontent.com/MohamedElashri/agrep/main/scripts/install.sh | VERSION=v0.1.1 bash
```

### Pre-compiled Binaries

Download archives for Linux, macOS, Windows, FreeBSD, OpenBSD, and NetBSD (`amd64`, `arm64`) from [GitHub Releases](https://github.com/MohamedElashri/agrep/releases/latest), and verify hashes against `checksums.txt`.

Windows archives (zip) are built but untested: CI runs only on Linux, and the install script does not support Windows. Download the zip and put `agrep.exe` on your `PATH`. Reports of what works and what doesn't are welcome.

Using GitHub CLI:
```sh
gh release download -R MohamedElashri/agrep --pattern '*_linux_amd64.tar.gz' --pattern checksums.txt
```

Direct download (Linux amd64 example):
```sh
TAG=$(curl -fsSLI -o /dev/null -w '%{url_effective}' https://github.com/MohamedElashri/agrep/releases/latest | sed 's#.*/##')
curl -fsSL "https://github.com/MohamedElashri/agrep/releases/download/$TAG/agrep_${TAG#v}_linux_amd64.tar.gz" | tar -xz
sudo mv agrep /usr/local/bin/
```

### Go Toolchain

```sh
go install github.com/MohamedElashri/agrep/cmd/agrep@latest
```

### Build from Source

Install Meson 1.3+, Ninja, and the Go version in `go.mod`.

```sh
git clone https://github.com/MohamedElashri/agrep.git
cd agrep
meson setup build-meson
meson compile -C build-meson
meson test -C build-meson --print-errorlogs
```

The stripped CLI is `build-meson/agrep`. Configure with `-Dformats=true` to include
HTML and EPUB extraction or `-Dbuildtype=debug` to retain debug symbols.
[Optional document formats](docs/INPUT.md#optional-html-and-epub-extraction)

Build the optional WebAssembly playground and website with `meson compile -C build-meson playground`. The site is written to `build-meson/playground-site/`.

### Updating

Check for a new release or update in place:

```sh
agrep --check-update    # check if a newer release is available
agrep --update          # download, verify, and update in place
agrep --update=v0.2.0   # update or switch to a specific version
```

## Search modes

| Need | Option | Detail |
| :--- | :--- | :--- |
| Exact spelling distinctions | `--profile=strict` | Keeps hamza, ta-marbuta, and alef-maksura distinct |
| High recall / skeleton | `--profile=loose` or `--rasm` | Folds consonants to dotless skeletons |
| Typographical / OCR errors | `--fuzzy[=N]` | Levenshtein edit distance over normalized codepoints |
| Regular expressions | `--regex` | Pattern syntax evaluated over normalized text |
| Non-Arabic orthographies | `--lang=fa`, `--lang=ur`, etc. | Language-specific equivalences (Persian, Urdu, Kurdish) |
| Legacy encodings | `--encoding=auto` | Automatic CP1256, ISO-8859-6, and UTF-16 decoding |

The matching line is always printed with its original source spelling. Emitted JSON `spans` and `-o` refer to decoded UTF-8 byte offsets in that original line.

## Documentation

| Topic | Document | Description |
| :--- | :--- | :--- |
| Overview & Quickstart | [index.md](docs/index.md) | Introduction, architecture, and getting started guide |
| CLI Reference | [CLI.md](docs/CLI.md) | Full list of flags, options, and JSON Lines format |
| Normalization | [NORMALIZATION.md](docs/NORMALIZATION.md) | Unicode rules and profiles (`search`, `strict`, `loose`, `lucene`, `camel`) |
| Matching Engines | [MATCHING.md](docs/MATCHING.md) | Dotless rasm, Myers fuzzy Levenshtein distance, regex |
| Languages & Encodings | [LANGUAGES.md](docs/LANGUAGES.md), [INPUT.md](docs/INPUT.md) | Persian, Urdu, Kurdish orthographies and transliteration |
| Web Playground | [PLAYGROUND.md](docs/PLAYGROUND.md) | [Live interactive demo](https://mohamedelashri.github.io/agrep/playground/) running in WebAssembly |
| Benchmarks | [BENCHMARKS.md](docs/BENCHMARKS.md) | Performance metrics and comparison suites |
| Agent Integration | [Agent Skill](.agents/skills/agrep-search/SKILL.md) | Search skill for Codex and Claude Code |

## Go packages

The CLI is built on three Go packages: `arabic` for normalization, `match` for literal, regex, and fuzzy matchers, and `scan` for streaming line search. See the [Go package guide](docs/PACKAGE.md).

```go
import "github.com/MohamedElashri/agrep/arabic"

// Normalized comparison treats diacritics and letter variants as equivalent:
same := arabic.Normalize("مَدْرَسَةٌ") == arabic.Normalize("مدرسه") // true
```

Documentation: [`arabic`](https://pkg.go.dev/github.com/MohamedElashri/agrep/arabic) · [`match`](https://pkg.go.dev/github.com/MohamedElashri/agrep/match) · [`scan`](https://pkg.go.dev/github.com/MohamedElashri/agrep/scan).

## License

MIT License. See [LICENSE](LICENSE).
