# Battery investigation — can the host read the headset's charge state?

Short answer: **not through anything Logitech exposed** for this receiver
generation. Details of what was checked, see [Home](Home) for the protocol.

## Checked

1. **Pairing.exe** — no battery/charge/power strings, and its complete
   command set (`0x00`, `0x01`, `0x08`, `0x80`) contains no battery query.
   Logitech's own utility never asked the dongle for battery.
2. **Consumer HID interface** (usage page `0x000C`) — 30 s listen with the
   headset connected: no reports pushed; feature-report reads (`0x00`–`0x08`)
   all fail. No battery strength element observed.
3. **Vendor interface status poll** — replies are exactly 3 bytes
   (`02 cmd status`); no battery payload.
4. **Public knowledge** — no protocol docs or tools exist for this receiver
   family (`0x0A29`/`0x0A2D`). All battery tooling for Logitech devices
   (Solaar, HeadsetControl, logitray, …) speaks HID++ on Unifying /
   LIGHTSPEED / Bolt receivers — a different protocol. The H800 manual
   documents battery only via the headset's own LED (red + beeping <10 %,
   amber while charging).

## Remaining unknown

The vendor protocol likely has more commands than the four the exe used
(the exe's report-classifier table hints at more input report types).
Battery *could* be a hidden command, but brute-force scanning is risky:

## Caution: dongles can crash under scanning

During a sequential command scan on macOS (hidapi, ~3 commands/s), the
receiver produced a read error, re-enumerated as
**"Logitech Wireless Headset TCM"** and then dropped off the bus entirely.
It recovered after replug. If you scan, do one unknown command per run and
re-verify link state after each.
