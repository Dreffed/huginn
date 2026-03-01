# File Manifest — Build Order

Tracks every file to be created, the phase it belongs to, and its status.

## Legend

- **Phase** — which delivery phase introduces this file
- **Status** — `pending` | `in-progress` | `done`

---

## Infrastructure (Phase 0)

| Status | File | Notes |
|---|---|---|
| pending | `main.py` | Entry point, screen loop, WiFi init |
| pending | `config.py` | Refresh intervals, LED mode, brightness |
| pending | `secrets.py.example` | Template for credentials |
| pending | `deploy.sh` | mpremote sync script |
| pending | `lib/__init__.py` | Package marker (empty) |
| pending | `lib/wifi.py` | WiFi connect, reconnect, status |
| pending | `lib/hub_client.py` | HTTP client wrapper for hub API |
| pending | `lib/renderer.py` | PicoGraphics shared draw helpers |
| pending | `lib/touch.py` | Touch input, debounce, swipe detection |
| pending | `lib/led.py` | 7-zone RGB LED control |
| pending | `lib/alert.py` | Piezo speaker helpers |
| pending | `screens/__init__.py` | Package marker (empty) |
| pending | `screens/base.py` | BaseScreen abstract class |

## Screens (Phases 1-5)

| Status | File | Phase | Notes |
|---|---|---|---|
| pending | `screens/dashboard.py` | 1 | Composite home screen |
| pending | `screens/calendar.py` | 2 | Today + week views |
| pending | `screens/weather.py` | 3 | Conditions + forecast + LED |
| pending | `screens/tasks.py` | 4 | Task list + filters + mark complete |
| pending | `screens/email.py` | 5 | Read-only email summary |

## Assets (Phases 1-3)

| Status | File | Phase | Notes |
|---|---|---|---|
| pending | `assets/icons/weather_clear.bmp` | 1 | 32x32 sun icon |
| pending | `assets/icons/weather_cloud.bmp` | 1 | 32x32 cloud icon |
| pending | `assets/icons/weather_rain.bmp` | 1 | 32x32 rain icon |
| pending | `assets/icons/weather_storm.bmp` | 1 | 32x32 storm icon |
| pending | `assets/icons/weather_snow.bmp` | 1 | 32x32 snow icon |
| pending | `assets/icons/calendar.bmp` | 2 | 32x32 calendar icon |
| pending | `assets/icons/task.bmp` | 4 | 32x32 checkbox icon |
| pending | `assets/icons/task_done.bmp` | 4 | 32x32 checked checkbox |
| pending | `assets/icons/email.bmp` | 5 | 32x32 envelope icon |
| pending | `assets/icons/email_flag.bmp` | 5 | 32x32 flagged envelope |
| pending | `assets/icons/nav_home.bmp` | 6 | 32x32 raven/home icon |
| pending | `assets/icons/alert.bmp` | 6 | 32x32 warning triangle |
| pending | `assets/icons/wifi_off.bmp` | 6 | 32x32 WiFi disconnected |

## Tests (Phase 7)

| Status | File | Notes |
|---|---|---|
| pending | `tests/__init__.py` | Package marker (empty) |
| pending | `tests/test_hub_client.py` | Mock HTTP, test parsing |
| pending | `tests/test_renderer.py` | Smoke test draw calls |
| pending | `tests/test_touch.py` | Debounce + swipe logic |
| pending | `tests/test_led.py` | Condition-to-colour mapping |

## Tooling (Phase 6-7)

| Status | File | Notes |
|---|---|---|
| pending | `tools/mock_hub/server.py` | Fixture HTTP server for desktop testing |
| pending | `tools/mock_hub/fixtures/` | JSON fixture files per endpoint |
