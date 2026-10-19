# Logitech Nano Receiver Protocol (wireless headset family)

Findings from reverse-engineering Logitech's 2012 **"Wireless Headset Pairing Assistant"**
(`Pairing.exe`, SHA-256 `80c1da56…5113`) plus live probes on macOS with the
Nano receiver **VID `0x046D`, PID `0x0A29`** (`0x0A2D` also supported — the
family covers the H600/H800/UE3500 headsets).

See also: [Protocol](Protocol) · [Reverse Engineering](Reverse-Engineering) · [Battery Investigation](Battery-Investigation)

## Summary

The receiver exposes two HID interfaces:

| Interface | Usage page | Purpose |
|-----------|-----------|---------|
| Consumer | `0x000C` (usage `0x01`) | media keys (mute/volume/track) from the headset |
| Vendor | `0xFFA0` (usage `0x01`) | pairing control — the protocol below |

Pairing control is done with **3-byte output reports** `[0x02, CMD, 0x00]`
(first byte is the report ID). The dongle answers each command with an
input report `[0x02, CMD, STATUS]` (echoed command byte + status).

## Commands

| Report     | CMD byte | Meaning                                              |
|------------|----------|------------------------------------------------------|
| `02 00 00` | `0x00`   | the exe's wizard "Next" action (no visible effect alone) |
| `02 08 00` | `0x08`   | **open the pairing window**                          |
| `02 80 00` | `0x80`   | poll pairing status                                  |
| `02 01 00` | `0x01`   | close/reset the pairing window                       |

The exe's pairing state machine runs a 3-second tick: on the first tick and
every 4th tick it sends `02 01 00` + `02 08 00` + `02 80 00`, otherwise just
`02 80 00`. Timeout after 30 ticks (~90 s) with error codes `0x65`–`0x69`.

## Status byte (live-verified)

| Status | Meaning |
|--------|---------|
| `0x20` | idle, no link, window closed |
| `0x04` | pairing window open, nothing linked |
| `0x10` | headset detected, linking in progress (lasts ~3 s) |
| `0x40` | headset paired and connected |

Typical successful pairing: `02 08 00` → `0x04` → (headset in pairing mode)
→ `0x10` → `0x40` within ~3 s.

## Headset-side pairing rituals (model-specific)

The dongle protocol is identical for every model; only the physical button
ritual differs. From the exe's per-model instruction pages (codenames in
parentheses):

| Model | Ritual — hold until the status light blinks fast |
|-------|--------------------------------------------------|
| **H800** ("havana") | set the device-selection switch to the free slot, hold **next-track + volume-up** |
| **H600** ("sucre")  | hold **volume-up + mic-mute** |
| **UE3500**          | press and hold the **power button for 9 seconds** |

Gotchas learned the hard way:
- On the H800, holding the **power button is not pairing mode** (that is the
  UE3500 ritual).
- An **already-paired slot will not re-pair** — move the H800's
  device-selection switch (USB / Bluetooth positions) to the free slot first.
- Opening the pairing window drops an existing headset link.

## Out of scope

This protocol does **not** cover Logitech Unifying, LIGHTSPEED, or Bolt
receivers (those speak HID++; see Solaar / ltunify). Modern Logitech
headsets will not pair with this dongle.

Implementation: [`h800pair.py`](https://github.com/thesebas/logitech-pair) —
`uvx --from git+https://github.com/thesebas/logitech-pair.git h800pair`
