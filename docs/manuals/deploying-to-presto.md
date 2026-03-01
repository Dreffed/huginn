# Deploying Code to the Pimoroni Presto

This guide covers how to get your code onto the Presto device, update it during development, and troubleshoot common issues.

---

## Prerequisites

- **Pimoroni Presto** with Pimoroni's MicroPython firmware installed
- **USB-C cable** connecting Presto to your dev machine
- **Python 3.x** on your dev machine
- **mpremote** installed: `pip install mpremote`
- (Optional) **Thonny IDE** for interactive editing on-device

---

## 1. Installing / Updating Firmware

Before deploying application code, the Presto needs Pimoroni's custom MicroPython firmware.

### Download

Get the latest `.uf2` firmware from the Pimoroni Presto releases page:
https://github.com/pimoroni/presto/releases

Choose the file named `pimoroni-presto-*.uf2`.

### Flash

1. **Disconnect** the Presto from USB.
2. **Hold the BOOTSEL button** on the back of the board.
3. **While holding BOOTSEL**, connect USB-C to your computer.
4. The Presto appears as a USB mass storage device (like a flash drive) named `RPI-RP2`.
5. **Drag and drop** the `.uf2` file onto the drive.
6. The device reboots automatically. Firmware is now updated.

After flashing, the Presto will restart into the MicroPython REPL.

---

## 2. Deploying Application Code

### Option A: deploy.sh (recommended for full sync)

The repo includes `deploy.sh` which syncs all application files to the device:

```bash
chmod +x deploy.sh
./deploy.sh
```

This runs:
```bash
mpremote connect auto fs cp -r screens/ :screens/
mpremote connect auto fs cp -r lib/ :lib/
mpremote connect auto fs cp -r assets/ :assets/
mpremote connect auto fs cp config.py :config.py
mpremote connect auto fs cp main.py :main.py
mpremote connect auto soft-reset
```

The script **does not deploy `secrets.py`** — see section 3 below.

### Option B: mpremote (individual files)

To push a single file after a quick edit:

```bash
# Copy a single file
mpremote connect auto fs cp screens/dashboard.py :screens/dashboard.py

# Restart the device to pick up changes
mpremote connect auto soft-reset
```

To copy an entire directory:

```bash
mpremote connect auto fs cp -r lib/ :lib/
```

### Option C: Thonny IDE

1. Open Thonny and select **MicroPython (RP2040)** as the interpreter (works for RP2350 too).
2. Thonny auto-detects the Presto on USB.
3. Use the file browser to navigate the device filesystem.
4. Open, edit, and save files directly on the device.
5. Press the green **Run** button to execute `main.py`.

Thonny is useful for interactive debugging but slower for bulk file sync.

---

## 3. Secrets (One-Time Setup)

`secrets.py` contains WiFi credentials and the hub URL. It is **never deployed by the script** and **never committed to git**.

First-time setup:

```bash
# Create your secrets file from the template
cp secrets.py.example secrets.py

# Edit with your actual values
# WIFI_SSID, WIFI_PASSWORD, HUB_BASE_URL, HUB_API_KEY

# Copy to device manually
mpremote connect auto fs cp secrets.py :secrets.py
```

You only need to do this once, or when credentials change.

---

## 4. Common mpremote Commands

| Command | Purpose |
|---|---|
| `mpremote connect auto` | Connect to the first available device |
| `mpremote connect auto fs ls :` | List files on device root |
| `mpremote connect auto fs ls :screens/` | List files in a directory |
| `mpremote connect auto fs cat :config.py` | View a file on device |
| `mpremote connect auto fs rm :screens/old.py` | Delete a file from device |
| `mpremote connect auto fs rmdir :old_folder/` | Remove an empty directory |
| `mpremote connect auto soft-reset` | Restart MicroPython (runs main.py) |
| `mpremote connect auto reset` | Hard reset the device |
| `mpremote connect auto repl` | Open interactive REPL |

### Specifying a port

If you have multiple serial devices, specify the port explicitly:

```bash
# Windows
mpremote connect COM3 fs ls :

# macOS / Linux
mpremote connect /dev/ttyACM0 fs ls :
```

---

## 5. Development Workflow

A typical edit-deploy-test cycle:

1. **Edit** files on your computer in your preferred editor.
2. **Deploy** with `./deploy.sh` (full sync) or `mpremote fs cp` (single file).
3. **Watch** the device — it soft-resets and runs `main.py` automatically.
4. **Debug** by opening the REPL: `mpremote connect auto repl`. Print statements in your code appear here.
5. **Interrupt** a running program with `Ctrl+C` in the REPL to drop back to the interactive prompt.

### Quick iteration (single file)

When iterating on one screen, skip the full deploy:

```bash
mpremote connect auto fs cp screens/weather.py :screens/weather.py && mpremote connect auto soft-reset
```

### Viewing console output

The Presto sends `print()` output over USB serial. To watch logs:

```bash
mpremote connect auto repl
```

Press `Ctrl+C` to interrupt the running program, `Ctrl+D` to soft-restart it.

---

## 6. Filesystem Management

The Presto uses a small flash filesystem. Keep it tidy.

### Check free space

```python
# In the REPL
import os
s = os.statvfs('/')
free_kb = (s[0] * s[3]) / 1024
print("Free: {:.0f} KB".format(free_kb))
```

### Clean up old files

```bash
# Remove a file
mpremote connect auto fs rm :old_file.py

# Remove a directory (must be empty first)
mpremote connect auto fs rmdir :old_dir/
```

### Factory reset (erase all user files)

If the filesystem gets corrupted or you want a clean start:

1. Flash the firmware again (section 1 above).
2. Re-deploy with `deploy.sh`.
3. Re-copy `secrets.py`.

---

## 7. Troubleshooting

| Problem | Solution |
|---|---|
| `mpremote` can't find device | Check USB cable (some are charge-only). Try a different port. On Windows, check Device Manager for the COM port. |
| "No module named 'presto'" | Firmware is not Pimoroni's build. Re-flash with the correct `.uf2` from Pimoroni releases. |
| Device unresponsive | Hold BOOTSEL + plug USB to enter bootloader mode. Re-flash firmware. |
| "ENOMEM" or memory errors | Reduce loaded modules. Check for large lists or unbounded buffers. Use `gc.collect()` and `gc.mem_free()` to diagnose. |
| WiFi won't connect | Verify SSID/password in `secrets.py`. Check that the network is 2.4GHz (RM2 does not support 5GHz). |
| Files not updating after deploy | Run `mpremote connect auto soft-reset` to restart. MicroPython caches imported modules — a restart clears the cache. |
| Thonny can't connect | Close any other serial monitors (mpremote repl, PuTTY). Only one program can use the serial port. |

---

## 8. References

- [Pimoroni Presto product page](https://shop.pimoroni.com/products/presto)
- [Pimoroni Presto GitHub (firmware + examples)](https://github.com/pimoroni/presto)
- [mpremote documentation](https://docs.micropython.org/en/latest/reference/mpremote.html)
- [MicroPython documentation](https://docs.micropython.org/en/latest/)
- [Thonny IDE](https://thonny.org/)
