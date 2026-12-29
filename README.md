# Urban History & Heritage Guide · ARA 6084

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6084/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6084/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Urban History & Heritage Guide logo">

**Guide to the architectural styles of the streets.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Guide to the architectural styles of the streets. The demo is offline and deterministic: same input, same output, every time.

- Read a facade in layers: roofline, windows, ornament, then the ground floor that changed most.
- Styles overlap and imitate each other; label uncertain cases as uncertain.
- Progress is information, not pressure: a slower city week is data for the plan, and real life sets the pace before any deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your neighbors, your home or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60840> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Street styles to identify** = `45.0`
- **Already identified** = `18.0`
- **Identified per walk** = `3.0`
- **Walks planned** = `7.0`

Outputs:

- **Still to identify**: `27.0`
- **Needed per walk**: `3.86`
- **Projected identified**: `39.0`
- **Progress so far (%)**: `40.0`

```console
$ ./bin/ara6084 demo
Urban History & Heritage Guide
{"agent": "ara6084", "name": "Urban History & Heritage Guide", "inputs": [45.0, 18.0, 3.0, 7.0], "result": [27.0, 3.86, 39.0, 40.0]}
$ ./bin/ara6084 calculate 45.0 18.0 3.0 7.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6084","port":60840}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your neighbors, home and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device; no data about neighbors or your home is sent anywhere. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. Respect heritage sites, local rules and permits; in a crowd or any emergency, follow local authorities and call the emergency services. Styles overlap and imitate each other; label uncertain cases as uncertain.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
