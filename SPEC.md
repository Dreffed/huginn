# Project Spec — huginn

## Overview

A MicroPython application for the Pimoroni Presto touchscreen device. The device acts as a personal information display, showing calendar events, tasks, weather, and email summaries fetched from the `caduceus` API running on the local network.

---

## Goals

- Always-on desk display showing personally relevant information
- Touch navigation between information screens
- Ambient RGB LED feedback (weather condition, time of day, alerts)
- Piezo speaker for event/task alerts
- Resilient WiFi — reconnects automatically, degrades gracefully
- Fast perceived performance via dashboard composite endpoint
- No direct external API calls from device — all data via hub

---

## Non-Goals

- No on-device OAuth2 or complex authentication
- No web server on the device
- No persistent local storage (beyond config)
- No OTA firmware updates (handled manually via USB)

---

## Screens

### 1. Dashboard (Home)
**File:** `screens/dashboard.py`  
**Refresh:** 60s  
**Layout:**
```
┌─────────────────────────────┐
│  Mon 20 Feb    18°C  ⛅      │  ← date + weather summary
├──────────────┬──────────────┤
│  NEXT EVENT  │  TASKS       │
│  14:00 Standup│ ☐ Review PR │
│  16:00 1:1   │ ☐ Send brief │
├──────────────┴──────────────┤
│  ✉ 3 unread   [●●●●●●○○]   │  ← email + LED strip indicator
└─────────────────────────────┘
```
**Touch:** tap any quadrant to deep-link to that screen.  
**Data:** `GET /v1/dashboard`

---

### 2. Calendar
**File:** `screens/calendar.py`  
**Refresh:** 120s  
**Modes:** Today view / Week view (toggle via top button)  
**Today layout:**
```
┌─────────────────────────────┐
│  ◄  TUESDAY 18 FEB  ►       │
├─────────────────────────────┤
│  09:00  Team standup        │
│  11:30  Client call         │
│  14:00  Architecture review │
│  ──────────────────         │
│  🎂 Sarah's birthday        │  ← anniversaries/birthdays
└─────────────────────────────┘
```
**Data:** `GET /v1/calendar/today`, `GET /v1/calendar/anniversaries`

---

### 3. Weather
**File:** `screens/weather.py`  
**Refresh:** 300s  
**Layout:**
```
┌─────────────────────────────┐
│  📍 Vancouver               │
│       ⛅ 18°C               │
│   Feels like 16°C           │
│   Humidity 72%  Wind 12km/h │
├─────────────────────────────┤
│  MON  TUE  WED  THU  FRI   │
│  🌧18  ☀22  ⛅19  🌧16  ☀21 │
└─────────────────────────────┘
```
**LED behaviour:** ambient LEDs reflect current condition  
- Sunny → warm yellow  
- Rain → blue pulse  
- Storm → purple rapid pulse  
- Snow → slow white fade  

**Data:** `GET /v1/weather/local`, `GET /v1/weather/forecast`  
**Config:** support named city overrides (Vancouver, London, etc.)

---

### 4. Tasks
**File:** `screens/tasks.py`  
**Refresh:** 120s  
**Layout:**
```
┌─────────────────────────────┐
│  TASKS  [ALL ▼]  [+ ADD]    │
├─────────────────────────────┤
│  ☑ Review architecture doc  │  ← completed (greyed)
│  ☐ Write Adscens brief  🔴  │  ← overdue
│  ☐ Send invoice         📅  │  ← has due date
│  ☐ Book dentist             │
│                             │
│  Source: Google · Hexoplan  │
└─────────────────────────────┘
```
**Touch:** tap checkbox to mark complete (POST to hub → hub updates source system)  
**Filter:** All | Today | Overdue | By source  
**Data:** `GET /v1/tasks`, `PATCH /v1/tasks/{id}/complete`

---

### 5. Email Summary
**File:** `screens/email.py`  
**Refresh:** 180s  
**Layout:**
```
┌─────────────────────────────┐
│  ✉ EMAIL  3 unread  2 flagged│
├─────────────────────────────┤
│ ★ David A.  Re: Arch review  │  ← flagged
│ ● Newsletter  Weekly digest  │  ← unread
│ ● GitHub    PR approved      │  ← unread
│   Pimoroni  Order shipped    │  ← read
│   Notion    Page shared      │
└─────────────────────────────┘
```
**Touch:** read-only — view only, no compose on device  
**Data:** `GET /v1/email/summary`, `GET /v1/email/messages`

---

## Navigation Model

```
         [swipe left/right or nav arrows]
Dashboard ←→ Calendar ←→ Weather ←→ Tasks ←→ Email
    ↑ (home button — long press returns here from any screen)
```

Bottom of every screen shows 5 small dots indicating current position.

---

## LED Ambient Modes

Configured via `config.py LED_MODE`:

| Mode | Behaviour |
|---|---|
| `weather` | Colour reflects current conditions (see Weather screen) |
| `time_of_day` | Dawn orange → day white → dusk red → night deep blue |
| `alerts` | Pulses red when overdue tasks or flagged emails exist |
| `static` | Solid configurable colour |
| `off` | LEDs off |

---

## Error States

Every screen must handle these gracefully (no crashes):

| Error | Display behaviour |
|---|---|
| WiFi disconnected | Show "Connecting…" overlay, retry every 10s |
| Hub unreachable | Show last cached data with "⚠ offline" badge |
| Hub returns error | Show error tile with status code |
| Parse failure | Show "Data error" tile, log to console |

---

## File List (to be created)

```
main.py
config.py
secrets.py.example
deploy.sh
screens/__init__.py
screens/base.py
screens/dashboard.py
screens/calendar.py
screens/weather.py
screens/tasks.py
screens/email.py
lib/__init__.py
lib/hub_client.py
lib/renderer.py
lib/touch.py
lib/led.py
lib/alert.py
lib/wifi.py
assets/fonts/          (bitmap fonts — source from Pimoroni repo)
assets/icons/          (32x32 BMP icons)
tests/test_hub_client.py
tests/test_renderer.py
README.md
```

---

## Dependencies (MicroPython built-ins used)

- `urequests` — HTTP client
- `ujson` — JSON parsing
- `utime` — time and sleep
- `network` — WiFi management
- `presto` — Pimoroni Presto hardware module
- `picographics` — display rendering
- `picosynth` / buzzer — piezo speaker

All available in Pimoroni's MicroPython build. No external package installation required.

---

## Open Questions / Future Enhancements

- [ ] Spotify / now playing screen (if hub connector added)
- [ ] Stock/crypto ticker screen
- [ ] Adscens.io AI governance status board
- [ ] Home Assistant integration screen (via hub)
- [ ] Touch-to-complete tasks (requires hub POST support)
- [ ] Notification push from hub via long-poll or WebSocket (MicroPython `uwebsockets`)
