# Reverse engineering Pairing.exe

`Pairing.exe` — "Logitech Wireless Headset Pairing Assistant", 2012,
PE32 GUI app built with **Qt 4.6.2** (MSVC 9), 250 KB.
SHA-256 `80c1da56144b9047b0a47018b87e9c9a46e02a6708456b639775c55d76985113`.

Analyzed statically (capstone disassembly, no decompiler — Hopper was
unavailable). Everything below is from static analysis plus live
verification on macOS through hidapi; see [Home](Home).

## Architecture

- Qt wizard UI (`QPairingScreen`, `dialog.cpp`) — three-step wizard with
  model selection, per-model pairing instructions, internet-linked help
  (`http://www.logitech.com/headsetpairing`).
- `DevicePairing.cpp` — the pairing state machine (3 s QTimer, 90 s timeout).
- `LWx*` classes — Logitech's HID abstraction (`LWxHIDDevice`,
  `LWxHIDDeviceWin`, `LWxHIDReport/Element/Capability`).

## How it talks to the dongle

1. `SetupDiGetClassDevs` + `HidD_GetHidGuid` enumerate HID devices;
   matches **VID `0x046D`** with **PID `0x0A29` or `0x0A2D`** (built as a
   `std::map` at `0x423bf8`–`0x423c4f`).
2. `CreateFileW(path, GENERIC_WRITE, FILE_SHARE_READ|WRITE, …)` opens the
   device; `HidD_SetOutputReport` / `HidD_GetInputReport` are resolved via
   `GetProcAddress` (stored in globals `0x4388b0`/`0x4388b4`).
3. Output reports are written through the vendor usage page **`0xFFA0`**
   (the sender at `0x4233f0` iterates the device's reports/elements and only
   uses elements on that page — `cmp eax, 0xffa0` at `0x423611`).

## Key code locations

| Address | What |
|---------|------|
| `0x423cb0` | `DevicePairing` ctor — 3000 ms timer (`0xBB8`), slot wiring |
| `0x4233f0` | command sender: builds the 3-byte report, sends via output report on usage page `0xFFA0` |
| `0x423740` / `0x423720` | helpers sending `02 01 00` (reset) / `02 00 00` |
| `0x4238f0` | tick handler (pairing state machine) |
| `0x423760` | incoming-report handler: classifies and maps to state codes 1–6 |
| `0x423d30` | report classifier: packs 4 bytes LE, matches a static table at `0x438498` |
| `0x423aa0` | pairing check / decision (error code `0x69` on communication failure) |
| `0x426d30` | translation/string table init (all UI messages) |
| `0x42a3f0` | `LWxHIDDevice` vtable (setReport at slot 35 → offset `0x8C`) |

## What was NOT found

- No battery/charge/level code of any kind (string + protocol scan).
- The exe sends only commands `0x00`, `0x01`, `0x08`, `0x80` — five call
  sites total, none model-conditional. All models pair over the identical
  dongle protocol; model selection only swaps instruction text.

## Open questions

- The report-classifier table (`0x438498`) holds signatures `0x3ED`–`0x3FA`
  with per-bit flags — input report types the exe expects but that were not
  observed live (our observed reports always start with `0x02`). Possibly
  async events (device arrival, join, failure) on other report IDs.
- Error codes `0x65`–`0x69` map to the UI's failure messages but were not
  correlated to specific dongle states.
