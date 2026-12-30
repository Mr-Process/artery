<div align="center">

<img src="docs/banner.svg" alt="artery — Route the flow. Answer on the dot." width="100%">

[![version](https://img.shields.io/badge/version-0.1.0-e11d48?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-e11d48?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-e11d48?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-passing-2ea043?style=flat-square)](#tests)
[![site](https://img.shields.io/badge/site-novaterraventures.digital-fb7185?style=flat-square)](https://novaterraventures.digital/artery/)

**Route the flow. Answer on the dot.**


Site: https://novaterraventures.digital/artery/

[What it does](#what-it-does) · [Build and run](#build-and-run) · [Usage](#usage) · [Tests](#tests) · [License](#license)

</div>

A small Blood project — A tiny HTTP server in Blood with two routes and a loopback test..

![artery running in a terminal](docs/screenshot.png)

## What it does

- `artery` starts an HTTP server on port 8099.
- `GET /` answers `ok`.
- `GET /hello/{name}` answers `hello <name>` (and `hello you` when the name is empty).

## Build and run

Requires Blood 0.0.26 or newer.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood build          # produces ./blood_net
```

## Usage

```sh
$ ./blood_net
http://localhost:8099/

$ curl -s http://localhost:8099/
ok

$ curl -s http://localhost:8099/hello/ada
hello ada
```

## Tests

Run on 2026-12-29 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check
```

blood test: `ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0`

## How it works

- `Hello` is an `http.App` layer with two routes registered in `routes` and answered in `handle`.
- `http.unmatched_response(req)` produces the standard 404 for unknown paths.
- `req.route_id` selects the handler; `req.param(0)` carries the `{name}` segment.
- The test provides `Hello` together with `http.Call.Loopback` so both routes run in-process.

## Project layout

| Path | What it is |
| --- | --- |
| `main.blood` | Source |
| `package.blood` | Source |
| `package.lock` | Lock file |
| `docs/screenshot.png` | Captured run |
| `docs/banner.svg` | Banner |
| `docs/logo.svg` | Mark |
| `VERSION` | Version |
| `CHANGELOG.md` | History |
| `LICENSE` | MIT licence |

## Getting help and contributing

- **Issues and questions:** open an [issue](https://github.com/Mr-Process/artery/issues).
- **Contributing:** fork the repo, work on a branch, run `blood check` and `blood test`, and open a pull request.
- **Maintainer:** NovaTerra Ventures LLC ([Mr-Process](https://github.com/Mr-Process)).
- **Status:** v0.1.0, built on Blood 0.0.26. Blood is pre-alpha, so expect the language to move before 1.0.

## License

Copyright © 2026 NovaTerra Ventures LLC. Released under the [MIT License](LICENSE).

## About Blood

[Blood](https://github.com/anomalyco/blood) is a general-purpose language that compiles to native code and WebAssembly, with compile-time ownership checking, structured concurrency and built-in testing. Blood is early pre-alpha and changes before 1.0.

Install it, then check this project:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
```
