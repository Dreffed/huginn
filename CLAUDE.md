# CLAUDE.md — Huginn — Presto Device

## Project Identity
**Name:** huginn  
**Purpose:** MicroPython application for the Pimoroni Presto 4" touchscreen desktop companion.  
**Target Hardware:** Pimoroni Presto (RP2350B, 480×480 IPS touchscreen, WiFi via RM2, RGB LEDs, piezo speaker)  
**Language:** MicroPython (no CPython, no pip packages — MicroPython-compatible libraries only)  
**Tooling:** Thonny IDE or `mpremote` CLI for deployment to device

---

## Architecture Summary

The Presto device is a **pure consumer** — it makes HTTP GET requests to the `caduceus` API and renders the responses. It does not authenticate with any external service directly. All data fetching, caching, and business logic lives in the hub.

```
Presto Device
├── main.py              ← entry point, launcher loop
├── screens/             ← one file per screen/view
│   ├── dashboard.py     ← composite home screen
│   ├── calendar.py      ← today + week view
│   ├── tasks.py         ← task list view
│   ├── weather.py       ← weather display
│   └── email.py         ← email summary
├── lib/
│   ├── hub_client.py    ← HTTP client wrapper for hub API
│   ├── renderer.py      ← shared drawing utilities
│   ├── touch.py         ← touch input handling
│   ├── led.py           ← RGB ambient LED control
│   └── alert.py         ← piezo speaker alerts
├── assets/
│   ├── fonts/           ← bitmap fonts
│   └── icons/           ← small icon bitmaps (weather, tasks etc)
├── secrets.py           ← WiFi credentials + hub URL (gitignored)
└── config.py            ← non-secret configuration
```

---

## Key Constraints (READ BEFORE CODING)

1. **MicroPython only.** No f-strings with complex expressions (keep them simple). No walrus operator. No `typing` module. No `dataclasses`. Use `ujson`, `urequests`, `utime` — the `u` prefixed stdlib.
2. **Memory is limited.** RP2350 has 520KB SRAM + 8MB PSRAM. Avoid large in-memory lists. Fetch only what you need to render. Free display buffers when switching screens.
3. **No OAuth2 on device.** All authenticated calls go through the hub. The device only calls the hub's REST API.
4. **WiFi must be resilient.** Always wrap WiFi operations in retry logic. The device may lose connection; it should reconnect gracefully without crashing.
5. **Touchscreen is capacitive.** Use Presto's built-in touch API (`presto.touch`). Implement debounce — do not register rapid duplicate taps.
6. **Display API.** Use `PicoGraphics` for all rendering. Understand pen management — always set pen before drawing. Use `presto.update()` to flush the framebuffer.
7. **Blocking calls block the display.** Use non-blocking patterns where possible. Show a loading indicator before any HTTP call.

---

## secrets.py Format (never commit this file)

```python
WIFI_SSID = "your_network"
WIFI_PASSWORD = "your_password"
HUB_BASE_URL = "http://192.168.x.x:8000"  # caduceus IP on local network
HUB_API_KEY = "your_api_key"              # if hub auth is enabled
```

---

## config.py

```python
# Refresh intervals (seconds)
DASHBOARD_REFRESH = 60
WEATHER_REFRESH = 300
CALENDAR_REFRESH = 120
TASKS_REFRESH = 120
EMAIL_REFRESH = 180

# Display
SCREEN_TIMEOUT = 0        # 0 = always on
BRIGHTNESS = 1.0

# LED ambient mode: "weather" | "time_of_day" | "static" | "off"
LED_MODE = "weather"

# Hub API version
API_VERSION = "v1"
```

---

## Screen Navigation Model

The UI uses a **card carousel** pattern consistent with Pimoroni's launcher. Screens are registered in `main.py` and cycled via left/right swipe or tap on navigation arrows. Each screen class exposes:

```python
class BaseScreen:
    def render(self, display, data):  ...  # draw to framebuffer
    def on_touch(self, x, y):         ...  # handle tap
    def get_data(self, client):       ...  # fetch from hub
    def refresh_interval(self):       ...  # seconds between auto-refresh
```

---

## Hub API Contract (what device expects)

All responses are JSON. Base URL from `secrets.HUB_BASE_URL`.

| Endpoint | Method | Response shape |
|---|---|---|
| `/v1/dashboard` | GET | `{calendar, weather, tasks, email}` |
| `/v1/calendar/today` | GET | `{date, events: [{time, title, location}]}` |
| `/v1/calendar/week` | GET | `{days: [{date, events: [...]}]}` |
| `/v1/weather/local` | GET | `{temp, feels_like, condition, icon, forecast: [...]}` |
| `/v1/tasks` | GET | `{tasks: [{id, title, due, source, done}]}` |
| `/v1/email/summary` | GET | `{unread, flagged, recent: [{from, subject, preview}]}` |
| `/v1/health` | GET | `{status, connectors: {name: ok/error}}` |

---

## Coding Standards

- **File length:** keep files under 200 lines. Split logically.
- **Error handling:** every network call wrapped in try/except. Display a friendly error tile on failure — never crash to REPL silently.
- **Comments:** comment *why*, not *what*. MicroPython has no docstring tooling worth using.
- **No global mutable state** outside of `main.py`'s screen registry.
- **Naming:** `snake_case` throughout. Screen classes are `PascalCase`.
- **Icons:** 32×32 pixel BMP files stored in `/assets/icons/`. Load once, cache in screen instance.

---

## Deployment

Files are deployed to the Presto via `mpremote` or Thonny. There is no automated CI/CD for the device itself (it's a physical device), but a `deploy.sh` helper script should exist at repo root:

```bash
#!/bin/bash
# deploy.sh — sync all files to connected Presto
mpremote connect auto fs cp -r screens/ :screens/
mpremote connect auto fs cp -r lib/ :lib/
mpremote connect auto fs cp -r assets/ :assets/
mpremote connect auto fs cp config.py :config.py
mpremote connect auto fs cp main.py :main.py
mpremote connect auto soft-reset
```

`secrets.py` is never deployed by script — copy manually once.

---

## Testing

MicroPython has limited testing tooling. Maintain a `tests/` folder with:
- `test_hub_client.py` — mock HTTP responses, test parsing logic
- `test_renderer.py` — smoke tests for draw calls (run on desktop MicroPython if available)

Use `unittest` (MicroPython's built-in subset).

---

## Related Project

See `caduceus` — the Docker-based backend this device talks to. API contract is the source of truth in `caduceus/docs/api-spec.md`.
