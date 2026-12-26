# N2AIE CW Keyboard Keyer kit

Type on a USB keyboard and send clean CW, or pick up your paddle. This kit is the board and the brains: a bare PCB plus a Waveshare RP2040-Zero already programmed with the keyer firmware. You add common through-hole parts.

## Features

- USB keyboard input with type-ahead: the OLED shows what you typed and what has been sent
- Iambic paddle input: Iambic A or B (B by default), plus single-paddle, ultimatic and bug modes
- 5–40 WPM, set from the keyboard (Up/Down arrows or command W)
- 700 Hz sidetone, adjustable from 300 to 1200 Hz, to a speaker or earphones
- Isolated key output (4N25 optocoupler) for any rig that takes a straight key. Tested on a Xiegu X6200
- 8 message memories (F1–F8, 47 characters each), recorded from the keyboard
- Your call sign is entered once from the keyboard (command Y); `#` sends it, typed live or inside a memory
- TinyKeyer-style command menu: weighting, dah/dit ratio, paddle reverse, tune, autospace and more
- Powered from the Zero's USB-C port

## What's in the kit

- PCB v7 (42.5 × 58 mm, 2-layer)
- Waveshare RP2040-Zero, programmed with keyer firmware v9 (shipped loose, no pins fitted)
- A printed quick-start sheet

You supply about a dozen common parts, a 0.96″ I2C OLED, a wired USB keyboard and a paddle. See the parts list.

**Price:** $27 including USPS Ground Advantage shipping to US addresses.

## How to order

1. **Email N2AIE** through the email link on [N2AIE's QRZ page](https://www.qrz.com/db/N2AIE). Give your call sign and say you'd like a keyer kit. Please don't order through GitHub issues: they're public.
2. **Pay $27 by PayPal goods & services.** N2AIE replies with the PayPal details. Goods & services gives both of us purchase protection.
3. **Your kit ships** by USPS Ground Advantage with tracking, to US addresses only.

You can also buy the kit from N2AIE's [**eBay listing**](https://www.ebay.com/itm/327527751952) (pay through eBay checkout) or his [**QRZ swapmeet post**](https://forums.qrz.com/index.php?threads/1013364/).

## Documentation

| Document | What it covers |
|---|---|
| [Quick-Start & Command Sheet (Markdown)](docs/Quick-Start_v3.md) | Building the board, first power-up, setting your call, keyboard keys, command menu, memories, firmware update and factory reset |
| [Quick-Start & Command Sheet (PDF)](docs/Quick-Start_v3.pdf) | The same guide, ready to print |
| [Parts list, PCB v7 (CSV)](docs/BOM_PCB_v7.csv) | Every part, with notes and which parts come in the kit |

## Firmware

The keyer firmware is closed source. Every kit ships with a programmed Zero, so you never need the Arduino IDE. If an update is released, owners get a `.uf2` file to drag onto the Zero (see "Firmware update" in the guide). Updating keeps your memories, call and settings.

## Questions

Open an issue on this repo, or contact N2AIE through the listing you bought from.

73, Vince N2AIE

© 2026 Vince Loschiavo, N2AIE. All rights reserved.
