# DIY Home Automation Organizer · ARA 4651

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4651/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4651/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="DIY Home Automation Organizer logo">

**diy home automation organizer with cards, collections, records and shared responsibilities.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

diy home automation organizer with cards, collections, records and shared responsibilities. The demo is offline and deterministic: same input, same output, every time.

- Everything in its box: label parts bins and cables once, and setup stops eating the first half hour on the bench.
- Automate low-voltage things first: sensors, battery lights and USB relays. Anything inside the wall or on household mains is a licensed electrician's job, not a weekend experiment.
- Progress is information, not pressure: a slower week is data for the plan, and safety checks come before speed on the bench.
- Everything stays on this device: export a local JSON backup you control; nothing about your projects or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:46510> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Items to organize (home automation projects)** = `16.0`
- **Already organized** = `4.0`
- **Organized per week** = `2.0`
- **Weeks available** = `6.0`

Outputs:

- **Still to organize**: `12.0`
- **Needed per week**: `2.0`
- **Projected organized**: `16.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4651 demo
DIY Home Automation Organizer
{"agent": "ara4651", "name": "DIY Home Automation Organizer", "inputs": [16.0, 4.0, 2.0, 6.0], "result": [12.0, 2.0, 16.0, 25.0]}
$ ./bin/ara4651 calculate 16.0 4.0 2.0 6.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4651","port":46510}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your maker data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: low-voltage electronics only (battery and USB), no accounts and no tracking. Never work on household mains wiring yourself: that belongs to a licensed professional, and drone flying follows your local rules. Automate low-voltage things first: sensors, battery lights and USB relays. Anything inside the wall or on household mains is a licensed electrician's job, not a weekend experiment.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (46xx · Robotics, Electronics & Maker Culture).
