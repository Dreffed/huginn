# Huginn 🐦‍⬛

> *Each morning Odin sends Huginn and Muninn to fly over all the world. Huginn is Thought — he observes, and returns with what matters.*

**Huginn** is a MicroPython application for the [Pimoroni Presto](https://shop.pimoroni.com/products/presto) 4" touchscreen desktop companion. It sits on your desk as an always-on personal information display — surfacing your calendar, tasks, email, and weather at a glance.

Huginn does not connect to the internet directly. It is the eye — the observer. All data fetching, caching, and service integration is handled by its counterpart, [**Caduceus**](https://github.com/dreffed/caduceus), the hub that moves between worlds on your behalf.

---

## What it shows

| Screen | Content |
|---|---|
| **Dashboard** | Today's events, next task, weather summary, unread email count |
| **Calendar** | Today and week view, birthdays and anniversaries |
| **Weather** | Current conditions, 5-day forecast, ambient LED mood lighting |
| **Tasks** | Aggregated tasks from Google, Hexoplan, and more |
| **Email** | Inbox summary — unread, flagged, recent messages |

---

## Hardware

- [Pimoroni Presto](https://shop.pimoroni.com/products/presto) — RP2350B, 480×480 IPS touchscreen, WiFi, 7-zone RGB LEDs, piezo speaker
- USB-C cable (for programming)
- Optional: LiPo battery for untethered desk use

---

## Architecture

```
┌─────────────┐   WiFi / HTTP    ┌─────────────────┐
│   Huginn    │ ──────────────►  │    Caduceus      │
│  (Presto)   │ ◄────────────── │   (Docker Hub)   │
│             │   JSON API       │                  │
│  MicroPython│                  │  FastAPI + Redis  │
│  Touchscreen│                  │  + RabbitMQ       │
└─────────────┘                  └─────────────────┘
                                         │
                              ┌──────────▼──────────┐
                              │  Google / Weather /  │
                              │  Tasks / Email / AI  │
                              └─────────────────────┘
```

---

## Getting Started

### 1. Prerequisites

- Pimoroni Presto with latest MicroPython firmware ([releases](https://github.com/pimoroni/presto/releases))
- Python 3.x on your dev machine (for `mpremote`)
- `mpremote` installed: `pip install mpremote`
- A running [Caduceus](https://github.com/dreffed/caduceus) instance on your local network

### 2. Clone

```bash
git clone https://github.com/dreffed/huginn.git
cd huginn
```

### 3. Configure

```bash
cp secrets.py.example secrets.py
```

Edit `secrets.py`:
```python
WIFI_SSID = "your_network"
WIFI_PASSWORD = "your_password"
HUB_BASE_URL = "http://192.168.x.x:8000"   # Caduceus IP on local network
HUB_API_KEY = ""                             # if Caduceus auth is enabled
```

Edit `config.py` for display, refresh intervals, and LED mode preferences.

### 4. Deploy to Presto

```bash
chmod +x deploy.sh
./deploy.sh
```

The deploy script uses `mpremote` to sync all files to the Presto and soft-reset the device. `secrets.py` is excluded from the script — copy it manually once:

```bash
mpremote connect auto fs cp secrets.py :secrets.py
```

---

## Project Structure

```
huginn/
├── main.py              ← entry point and screen loop
├── config.py            ← non-secret configuration
├── secrets.py.example   ← template (never commit secrets.py)
├── deploy.sh            ← mpremote deployment script
├── screens/
│   ├── base.py          ← BaseScreen class
│   ├── dashboard.py     ← composite home screen
│   ├── calendar.py      ← today + week view
│   ├── weather.py       ← weather + LED ambient mode
│   ├── tasks.py         ← aggregated task list
│   └── email.py         ← email summary
├── lib/
│   ├── hub_client.py    ← HTTP client for Caduceus API
│   ├── renderer.py      ← shared PicoGraphics utilities
│   ├── touch.py         ← touch input + debounce
│   ├── led.py           ← 7-zone RGB ambient LED control
│   ├── alert.py         ← piezo speaker alerts
│   └── wifi.py          ← WiFi management + retry logic
├── assets/
│   ├── fonts/           ← bitmap fonts
│   └── icons/           ← 32×32 BMP icons (raven, weather, tasks...)
└── tests/
    ├── test_hub_client.py
    └── test_renderer.py
```

---

## LED Ambient Modes

Huginn's 7-zone RGB LEDs reflect the world around you:

| Mode | Behaviour |
|---|---|
| `weather` | Colour reflects conditions — yellow sun, blue rain, purple storm, white snow |
| `time_of_day` | Dawn orange → day white → dusk red → night deep blue |
| `alerts` | Pulses red when overdue tasks or flagged emails exist |
| `static` | Solid configurable colour |
| `off` | LEDs off |

---

## API Dependency

Huginn consumes the [Caduceus](https://github.com/dreffed/caduceus) REST API. See [Caduceus API spec](https://github.com/dreffed/caduceus/blob/main/docs/api-spec.md) for the full contract.

---

## Mythological Context

In Norse mythology, Odin sends two ravens each morning — **Huginn** (*Thought*) and **Muninn** (*Memory*) — to fly across all nine realms and report back what they observe. Huginn is the active observer, the one that goes out and *sees*.

The Presto sits on your desk and does the same — it observes your world and surfaces what matters. The staff that enables it to reach across realms is [**Caduceus**](https://github.com/dreffed/caduceus).

> *"Huginn and Muninn fly every day over all the world; I worry for Huginn that he may not return, but I worry more for Muninn."* — Grímnismál

---

## Documentation

| Document | Description |
|---|---|
| [Project Spec](SPEC.md) | Full specification — screens, layouts, API contract, error states |
| [Design Plan](docs/planning/design-plan.md) | Phased delivery plan with acceptance criteria and risk register |
| [File Manifest](docs/planning/file-manifest.md) | Every file to be created, mapped to delivery phase |
| [Deploying to Presto](docs/manuals/deploying-to-presto.md) | How to flash firmware, deploy code, and troubleshoot the device |

---

## Future Enhancements

- Spotify now-playing screen
- Home Assistant integration screen
- Adscens.io AI governance status board
- Touch-to-complete tasks
- Notification push via WebSocket from Caduceus
- **Muninn** — a companion archiving/memory service (the name is waiting)

---

## Related Projects

- [**Caduceus**](https://github.com/dreffed/caduceus) — the integration hub this device talks to
