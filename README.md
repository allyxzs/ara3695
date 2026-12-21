# Place Memory & Travel Journals Route Planner · ARA 3695

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Plans a route over journal places from your own distance and pace: moving time, stops and overall pace (no external map or navigation).** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Plans a route over journal places from your own distance and pace: moving time, stops and overall pace (no external map or navigation). The demo is offline and deterministic: same input, same output, every time.

- Distance and pace are your numbers: this tool does the arithmetic, it does not fetch a map.
- Stops are part of the route, not a failure of it; budget them honestly.
- Overall pace (with stops) is the number to tell whoever waits for you.
- Rough ground multiplies moving time; pick the terrain variant before trusting the total.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:36950> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Distance (km, your number)** = `15.0`
- **Moving speed (km/h)** = `4.5`
- **Stops** = `3.0`
- **Minutes per stop** = `10.0`

Outputs:

- **Total time (hours)**: `3.83`
- **Moving time (hours)**: `3.33`
- **Stop time (hours)**: `0.5`
- **Overall pace (min/km)**: `15.33`

```console
$ ./bin/ara3695 demo
Place Memory & Travel Journals Route Planner
{"agent": "ara3695", "name": "Place Memory & Travel Journals Route Planner", "inputs": [15.0, 4.5, 3.0, 10.0], "result": [3.83, 3.33, 0.5, 15.33]}
$ ./bin/ara3695 calculate 15.0 4.5 3.0 10.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3695","port":36950}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning aid, not navigation: this agent has no external map, no GPS and no live data - every distance, scale, offset and declination is a number you type from your own map or plan. Route, bearing and effort math is exact for the stated model (flat local offsets, Naismith-style effort), but real terrain, weather, closures and your condition decide the day. Always carry a real map and compass and check official sources before going.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (36xx · Maps, Territories & Orientation).
