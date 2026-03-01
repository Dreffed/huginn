# Huginn Design Plan

## Delivery Overview

This plan breaks the SPEC.md into deliverable phases. Each phase produces a working device that can be deployed and tested on the Presto hardware. Later phases layer on additional screens and features.

---

## Phase 0 — Scaffold & Infrastructure

**Goal:** Bootable device with WiFi, hub connectivity, and the screen loop running — but no real screens yet. This is the foundation everything else builds on.

### Deliverables

| File | Purpose |
|---|---|
| `main.py` | Entry point: init display, connect WiFi, register screens, run main loop |
| `config.py` | Refresh intervals, display settings, LED mode, API version |
| `secrets.py.example` | Template for WiFi and hub credentials |
| `deploy.sh` | mpremote deployment script |
| `lib/__init__.py` | Package marker |
| `lib/wifi.py` | Connect, reconnect with retry, status check |
| `lib/hub_client.py` | HTTP GET/PATCH wrapper, JSON parsing, error handling, timeout |
| `lib/renderer.py` | Shared PicoGraphics helpers: clear, text, rect, load icon, nav dots |
| `lib/touch.py` | Touch read with debounce, swipe detection (left/right), tap regions |
| `lib/led.py` | 7-zone RGB control, mode dispatcher (weather/time/alerts/static/off) |
| `lib/alert.py` | Piezo tone helpers (beep, alert pattern) |
| `screens/__init__.py` | Package marker |
| `screens/base.py` | `BaseScreen` abstract class with `render`, `on_touch`, `get_data`, `refresh_interval` |

### Key Design Decisions

- **Main loop** is a simple `while True` that: checks touch input, checks if current screen needs refresh, calls `get_data` + `render`, calls `presto.update()`, sleeps briefly.
- **Screen registry** is an ordered list in `main.py`. Swipe left/right changes index. Long-press returns to index 0 (Dashboard).
- **WiFi wrapper** exposes `ensure_connected()` which is called before every hub request. Returns bool. If disconnected, shows overlay via renderer and retries every 10s.
- **hub_client.py** adds the base URL, API version prefix, and optional API key header. Returns parsed JSON or a structured error dict `{ok: False, status: int, msg: str}`.
- **renderer.py** owns pen allocation. Screens call `renderer.draw_text(display, x, y, text, size, color_name)` rather than managing pens directly. Keeps pen count bounded.
- **Touch debounce** ignores taps within 300ms of previous tap. Swipe detection uses x-delta threshold of 60px.

### Acceptance Criteria

- [ ] Device boots, connects to WiFi, shows "Huginn" splash screen
- [ ] Cycling between placeholder screens via swipe works
- [ ] hub_client can reach `/v1/health` and print response to console
- [ ] WiFi disconnect/reconnect scenario works without crash
- [ ] deploy.sh successfully syncs files to device

---

## Phase 1 — Dashboard Screen

**Goal:** The home screen that composites data from the `/v1/dashboard` endpoint.

### Deliverables

| File | Purpose |
|---|---|
| `screens/dashboard.py` | `DashboardScreen` — renders date, weather summary, next events, tasks, email count |
| `assets/icons/weather_*.bmp` | 32x32 icons for weather conditions (sun, cloud, rain, storm, snow) |

### Layout Implementation

```
480px wide, 480px tall

Row 0 (0-60): Date string left-aligned, weather icon + temp right-aligned
Row 1 (70-260): Two columns — left: next 2 events, right: top 3 tasks
Row 2 (270-360): Email unread count + flagged count
Row 3 (380-420): LED strip status bar
Row 4 (430-470): Navigation dots (5 dots, first filled)
```

### Touch Zones

| Region | Action |
|---|---|
| Top-right (weather) | Navigate to Weather screen |
| Left column (events) | Navigate to Calendar screen |
| Right column (tasks) | Navigate to Tasks screen |
| Bottom (email) | Navigate to Email screen |

### Acceptance Criteria

- [ ] Dashboard renders all four data quadrants from `/v1/dashboard` response
- [ ] Tapping a quadrant navigates to the correct screen
- [ ] Auto-refreshes every 60s
- [ ] Shows "offline" badge if hub unreachable, displays last data

---

## Phase 2 — Calendar Screen

**Goal:** Today view and week view with event listing.

### Deliverables

| File | Purpose |
|---|---|
| `screens/calendar.py` | `CalendarScreen` — today view (default), week toggle |
| `assets/icons/calendar.bmp` | Calendar icon |

### Design Notes

- **Today view** lists events chronologically. All-day events at top. Birthdays/anniversaries at bottom.
- **Week view** shows 7 columns (Mon-Sun), each with condensed event count and first event title truncated.
- Toggle between views via a button drawn at top-right ("Today" / "Week").
- Left/right arrows at top allow day navigation in today view (but only current day loads from `/v1/calendar/today` — future days via `/v1/calendar/week`).

### Acceptance Criteria

- [ ] Today view renders events from `/v1/calendar/today`
- [ ] Week view renders from `/v1/calendar/week`
- [ ] View toggle works via touch
- [ ] Empty state: "No events today" message
- [ ] Auto-refreshes every 120s

---

## Phase 3 — Weather Screen

**Goal:** Current conditions and 5-day forecast with LED integration.

### Deliverables

| File | Purpose |
|---|---|
| `screens/weather.py` | `WeatherScreen` — current conditions + forecast row |
| `assets/icons/weather_*.bmp` | Reuse from Phase 1 if already created, add any missing |

### LED Integration

When the weather screen is active (or `LED_MODE == "weather"` globally), `led.py` is called with the current condition code. Mapping:

| Condition | LED Colour | Pattern |
|---|---|---|
| Clear/Sunny | Warm yellow (255, 200, 50) | Solid |
| Cloudy | Soft white (200, 200, 200) | Solid |
| Rain | Blue (50, 100, 255) | Slow pulse |
| Storm | Purple (150, 50, 255) | Rapid pulse |
| Snow | White (255, 255, 255) | Slow fade in/out |

### Acceptance Criteria

- [ ] Current temp, feels-like, humidity, wind displayed
- [ ] 5-day forecast row rendered with icons and temps
- [ ] LED colour matches current condition
- [ ] Auto-refreshes every 300s

---

## Phase 4 — Tasks Screen

**Goal:** Aggregated task list with filtering and mark-complete.

### Deliverables

| File | Purpose |
|---|---|
| `screens/tasks.py` | `TasksScreen` — scrollable task list with filters |
| `assets/icons/task.bmp` | Task/checkbox icons |

### Design Notes

- Tasks sorted: overdue first (red accent), then due today, then remaining.
- Completed tasks shown greyed at bottom (last 3 max, then hidden).
- Filter bar at top: All | Today | Overdue — rendered as tappable text buttons.
- Source badge shown per task (small text, right-aligned).
- **Mark complete:** tap checkbox area sends `PATCH /v1/tasks/{id}/complete` via hub_client. Show brief "Done!" feedback, then refresh.

### Scrolling

480px can show ~8 task rows at 50px each (plus header/nav). If more tasks exist, show a down-arrow indicator. Swipe up/down scrolls the list. Track `scroll_offset` in screen state.

### Acceptance Criteria

- [ ] Task list renders from `/v1/tasks`
- [ ] Overdue tasks highlighted red
- [ ] Filter toggles work
- [ ] Tap-to-complete sends PATCH and updates display
- [ ] Scroll works for lists > 8 items
- [ ] Auto-refreshes every 120s

---

## Phase 5 — Email Screen

**Goal:** Read-only email summary display.

### Deliverables

| File | Purpose |
|---|---|
| `screens/email.py` | `EmailScreen` — unread/flagged counts, message list |
| `assets/icons/email.bmp` | Envelope icon |

### Design Notes

- Header row: envelope icon, unread count, flagged count.
- Message list: flagged first (star icon), then unread (dot), then read.
- Each row: sender (truncated 15 chars), subject (remaining width).
- Read-only — no tap actions beyond navigation.
- Show max 8 messages. No scrolling in v1 (simplicity).

### Acceptance Criteria

- [ ] Unread and flagged counts displayed
- [ ] Message list renders with correct icons (star, dot, none)
- [ ] Flagged messages sorted to top
- [ ] Auto-refreshes every 180s

---

## Phase 6 — Polish & Error Handling

**Goal:** Harden all error paths, add loading states, finalize LED modes.

### Deliverables

| File | Changes |
|---|---|
| `lib/renderer.py` | Add `draw_loading()`, `draw_error_tile()`, `draw_offline_badge()` helpers |
| `lib/led.py` | Implement `time_of_day` and `alerts` LED modes |
| `lib/alert.py` | Implement piezo patterns for event reminders |
| All screens | Wrap `get_data` with loading indicator, handle all error dict responses |

### Error Handling Matrix

| Scenario | Behaviour |
|---|---|
| WiFi down | "Connecting..." overlay with spinner dots, retry 10s |
| Hub unreachable | Show last rendered data + "offline" badge top-right |
| Hub 4xx/5xx | Show error tile: "Hub error: {status}" |
| JSON parse fail | Show "Data error" tile, print traceback to console |
| Touch during load | Queue touch event, process after render completes |

### LED Alert Mode

When `LED_MODE == "alerts"`:
- Check task list for overdue count and email for flagged count.
- If either > 0, pulse red at 1Hz.
- If both == 0, solid dim green ("all clear").

### Acceptance Criteria

- [ ] Loading spinner shown before every HTTP call
- [ ] All four error states render correctly
- [ ] time_of_day LED mode cycles through 24h colour ramp
- [ ] alerts LED mode pulses for overdue/flagged items
- [ ] Piezo beeps on event start time (if device is on that screen)

---

## Phase 7 — Tests & Documentation

**Goal:** Unit tests for testable modules, finalize docs.

### Deliverables

| File | Purpose |
|---|---|
| `tests/__init__.py` | Package marker |
| `tests/test_hub_client.py` | Mock HTTP responses, verify parsing and error handling |
| `tests/test_renderer.py` | Smoke test draw calls (verify no exceptions) |
| `tests/test_touch.py` | Test debounce timing and swipe detection logic |
| `tests/test_led.py` | Test colour mapping for weather conditions |

### Testing Strategy

MicroPython's `unittest` is limited. Tests focus on pure logic (no hardware):
- **hub_client:** mock `urequests.get` return values, test JSON parsing, error dict generation.
- **touch:** feed synthetic (x,y,time) sequences, verify debounce and swipe output.
- **led:** feed condition strings, verify RGB tuple output.
- **renderer:** call draw functions with a mock display object, verify no crash.

Tests run on desktop MicroPython (`micropython` binary) or CPython with a thin compatibility shim for `ujson`/`utime`.

### Acceptance Criteria

- [ ] All tests pass on desktop MicroPython or CPython
- [ ] `tests/` folder included in repo, excluded from deploy.sh

---

## Dependency Graph

```
Phase 0 (Infrastructure)
   │
   ├──► Phase 1 (Dashboard)
   │       │
   │       ├──► Phase 2 (Calendar)
   │       ├──► Phase 3 (Weather)
   │       ├──► Phase 4 (Tasks)
   │       └──► Phase 5 (Email)
   │               │
   │               ▼
   │         Phase 6 (Polish)
   │               │
   │               ▼
   └────────► Phase 7 (Tests & Docs)
```

Phases 2-5 can be developed in parallel once Phase 1 is complete, since each screen is independent. Phase 6 requires all screens to exist. Phase 7 can start alongside Phase 6.

---

## Risk Register

| Risk | Impact | Mitigation |
|---|---|---|
| Memory pressure with 5 screens loaded | Crash / OOM | Lazy-load screen modules. Only import current + adjacent screens. Free display buffers on screen switch. |
| PicoGraphics pen limit (256 pens) | Rendering errors | Centralise pen allocation in renderer.py. Reuse pens by name. Never allocate in loops. |
| WiFi drops mid-request | Hung request, blocked display | Set urequests timeout to 5s. Wrap in try/except. Show cached data. |
| Touch false positives | Unintended navigation | 300ms debounce. Require 60px delta for swipe. Ignore taps during screen transitions. |
| Hub API not ready | Can't test screens | Build a mock server (simple Python HTTP server returning fixture JSON) for local dev. |
| Bitmap font/icon sizing | Layout breaks | Define a grid system in renderer.py. Test with placeholder rectangles before real assets. |

---

## Asset Requirements

### Icons (32x32 BMP, 16-colour or 256-colour)

| Filename | Description |
|---|---|
| `weather_clear.bmp` | Sun |
| `weather_cloud.bmp` | Cloud |
| `weather_rain.bmp` | Rain cloud |
| `weather_storm.bmp` | Lightning |
| `weather_snow.bmp` | Snowflake |
| `calendar.bmp` | Calendar page |
| `task.bmp` | Checkbox |
| `task_done.bmp` | Checked checkbox |
| `email.bmp` | Envelope |
| `email_flag.bmp` | Flagged envelope |
| `nav_home.bmp` | Home / raven icon |
| `alert.bmp` | Warning triangle |
| `wifi_off.bmp` | WiFi disconnected |

### Fonts

Use Pimoroni's built-in bitmap fonts via PicoGraphics (`bitmap6`, `bitmap8`, `bitmap14_outline`). No custom font files needed for v1.

---

## Memory Budget (Estimated)

| Component | Estimate |
|---|---|
| MicroPython runtime | ~100KB |
| PicoGraphics framebuffer (480x480x16bpp) | ~450KB |
| Screen module (loaded) | ~5-10KB each |
| Icon cache (13 icons x ~2KB) | ~26KB |
| HTTP response buffer | ~4KB |
| **Total** | **~600KB** |

RP2350 has 520KB SRAM + 8MB PSRAM. The framebuffer will live in PSRAM. Working set fits comfortably, but we should still lazy-load screens and free icon references on screen switch as a precaution.

---

## Open Decisions

1. **Scrolling implementation** — MicroPython has no UI framework. Tasks screen scrolling needs manual y-offset tracking and re-render on swipe-up/down. Decide whether to also add scrolling to email screen.
2. **Data caching strategy** — Should we cache last successful response per screen in a dict, or write to flash? Dict is simpler but lost on reboot. Flash survives reboot but adds wear. Recommend: in-memory dict only for v1.
3. **Mock hub server** — Need a simple Flask/FastAPI fixture server for desktop testing. Could live in `tools/mock_hub/` or in the caduceus repo. Recommend: keep in huginn repo under `tools/` for self-contained dev.
4. **Icon creation workflow** — Hand-draw in Aseprite? Generate from SVG? Use existing Pimoroni example icons? Decide before Phase 1 begins.
