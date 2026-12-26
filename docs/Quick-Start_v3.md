# N2AIE CW Keyboard Keyer — Quick-Start & Command Sheet

v3 · Dec 26, 2026 · for firmware v9 and PCB v7

## What's in the kit

Type on a USB keyboard and the keyer sends it as CW. Plug in your iambic paddle for hand sending. A 0.96″ OLED shows what you type, the speed and the mode. The key output is isolated (4N25 optocoupler), so it is safe on any rig with a straight-key input.

- **In the envelope:** one bare PCB v7 (42.5 × 58 mm) and one Waveshare RP2040-Zero, already programmed with keyer firmware v9. The Zero comes loose, with no pins fitted.
- **You supply:** the parts in the list below, a small speaker or earphones, a wired USB keyboard, a paddle, two 3.5 mm stereo cables, and a USB-C cable with a 5 V USB supply or a computer port. The USB-C cable powers the keyer; it needs no other supply.
- **Ships blank:** all 8 message memories are empty and no call sign is set. You enter your own from the keyboard (see below).
- **The firmware is ready to run.** You never need the Arduino IDE. If an update is released, you get a .uf2 file and drag it onto the Zero.

## Building the board

All parts are through-hole. Fit the low parts first: resistors, then the transistor, the 4N25, the switch, C1, the header and the jacks, and the Zero last.

| Ref | Qty | Part | Notes |
| --- | --- | --- | --- |
| U1 | 1 | Waveshare RP2040-Zero (supplied) | USB-C toward the board's top edge, as on the silkscreen. Solder it straight to the board with pin strips, or fit two 1×9 female strips (rows 15.24 mm apart) to make it removable |
| J2 | 1 | USB-A female, right angle (Molex 67643-3910) | Keyboard socket on the right edge |
| J3, J4, J5 | 3 | PJ-324M 3.5 mm stereo jack, 5 pin, threaded | Paddle, speaker, key out. Pins 3 and 4 are not used |
| J1 | 1 | 1×4 female header, 2.54 mm | The OLED plugs in here, marked G V C D (GND, 3V3, SCL, SDA) |
| OLED | 1 | 0.96″ 128×64 I2C SSD1306 module | **Check your module's pin order:** some swap GND and VCC. It must read GND, VCC, SCL, SDA to match J1 |
| SW1 | 1 | 6 × 6 mm tact switch | Command button |
| U2 | 1 | 4N25 optocoupler, DIP-6 (socket optional) | Dot (pin 1) on the square pad |
| Q1 | 1 | 2N2222A, PN2222A or S9013, TO-92 | Match E, B, C to the silkscreen |
| R1 | 1 | 220 Ω (180–330 Ω OK) | Mounted standing |
| R2 | 1 | 1 kΩ | Mounted standing |
| R3 | 1 | 47 Ω | Mounted standing |
| C1 | 1 | 100 µF 16 V electrolytic, up to 6.3 mm diameter, 2.0 mm pitch | + lead in the square pad. It can be laid on its side to keep the build low |
| — | 3 | M3 screws and standoffs | Optional, for a case |

**Jack wiring:**

- **J3 Paddle:** tip = dit, ring = dah, sleeve = ground. If your paddle comes out backwards, use command **N** instead of rewiring.
- **J4 Speaker:** tip = audio, sleeve = ground. A small speaker or earphones.
- **J5 Key out:** tip and sleeve go to the rig's key jack. It is isolated from the keyer's ground. Set the rig to **straight key** mode, because the keyer does the iambic timing itself.

Before power-up, check for solder bridges, the 4N25 dot, C1's polarity and the OLED's pin order.

## First power-up

1. Plug a wired USB keyboard into the USB-A socket, the paddle into PADDLE and a speaker into SPKR.
2. Power the keyer through the Zero's USB-C port.
3. The OLED shows **CW Keyer v9** and **No call set**.
4. **Set your call:** press **F9** (or the Win key, or hold the command button for under a second), then **Y**. Type your call (A–Z, 0–9 and /, up to 11 characters) and press **Enter**. The keyer sends it back on the sidetone so you can check it. It is saved, so you do this only once.
5. Type a few words. Text shown inverted has not been sent yet. Sending starts after 3 characters, or after a 1.5 s pause in typing.
6. Connect KEY OUT to your rig (straight-key mode) and try it into a dummy load.

**Out of the box:** 18 WPM, Iambic B, sidetone 700 Hz, weighting 50, dah/dit ratio 3.0. Speed range is 5–40 WPM, set with the Up/Down arrows (or command W); there is no speed knob.

**Command button:** a short press switches between Iambic A and B. Holding it about 0.7 s opens the command menu. Any press stops Tune.

## Keyboard keys

| Key | What it does |
| --- | --- |
| Letters, figures, punctuation | Sent as CW, typed ahead of what is being sent |
| Backspace | Removes the last character not yet sent |
| Esc | Clears everything not yet sent |
| Enter | Word space |
| Up / Down (or Page Up / Page Down) | Speed up or down 1 WPM |
| F1 … F8 | Send message memory 1 … 8 |
| Shift + F1 … F8 | Record memory 1 … 8 |
| F9 or Win key | Command menu |
| F10 | List all memories (then 1–8 shows one in full; any other key goes back) |
| F11 | Help screen |
| F12 | Clears sent text off the screen (unsent text is kept) |
| # | Sends your call sign, typed live or inside a memory |

**Prosigns:** + = AR · = = BT · < = SK · > = KN · & = AS

**Paddle first:** touching the paddle stops keyboard sending and clears whatever was still waiting.

## Command menu

Open it with **F9**, the **Win** key, or by holding the command button. Then press one letter. **X** or **Esc** leaves the menu. Settings are saved and kept through power-off.

| Key | Command | Key | Command |
| --- | --- | --- | --- |
| A | Iambic A | B | Iambic B |
| C | Single paddle | D | Ultimatic |
| G | Bug (dits automatic, dahs by hand) | K | Ultimatic buffers on/off |
| W | Speed \* (5–40 WPM) | F | Sidetone pitch \* (300–1200 Hz) |
| L | Weighting \* (25–75, 50 = normal) | J | Dah/dit ratio \* (2.0–4.5) |
| H | Weighting and ratio back to 50 / 3.0 | E | Announce the speed in CW |
| ? | Status: speed, mode, weighting, ratio | I | Transmit on/off (sidetone only when off) |
| N | Paddle reverse | O | Sidetone on/off |
| T | Tune: key down until any key, the paddle or 30 s | Z | Autospace on/off |
| M | Show the memories | Y | Set your call sign |
| R | Factory reset (press R again to confirm) | X / Esc | Leave the menu |

\* **Adjusting:** left paddle or Left/Down arrow lowers it, right paddle or Right/Up arrow raises it, and a squeeze or Enter finishes.

## Memories

- **Record:** press **Shift + F1** (to F8), type up to 47 characters (spaces count), then **Enter** to save or **Esc** to cancel. Use **#** for your call, so one memory works however your call changes (for example `CQ CQ DE # # K`).
- **Send:** press **F1** to **F8**. An empty memory shows "F1 empty" and sends nothing.
- **Clear one:** record it with nothing typed and press Enter.
- **Look:** F10 or menu **M** lists all eight.

Memories, your call and all settings are kept in flash through power-off.

## Firmware update and factory reset

- **Update:** unplug the keyer. Hold the **BOOT** button on the Zero and plug in USB-C to a computer, then let go. A drive called **RPI-RP2** appears. Drag the new .uf2 file onto it and the keyer restarts. Your memories, call and settings are kept.
- **Factory reset:** command menu, **R**, then **R** again. It clears all memories, your call and all settings back to the defaults above.

## Help

Questions or problems: open an issue at github.com/n2aie/N2AIE-CW-Keyboard-kit, or contact N2AIE through the listing you bought from. The latest guide and parts list are there too. 73 and enjoy the keyer.
