# Eyelash Sofle (personal ZMK config)

My ZMK firmware for the Eyelash Sofle wireless split keyboard (nice!nano v2 in each half).
Forked from [a741725193/zmk-sofle](https://github.com/a741725193/zmk-sofle); the keymap is
ported from the Vial layout of my other split keyboard.

## Keymap

Each half has 6 columns and 5 thumb keys; the left half also has a rotary encoder, and the
middle has a 5-way joystick. Keymap source: [`config/eyelash_sofle.keymap`](config/eyelash_sofle.keymap).

![Eyelash Sofle keymap](keymap.svg)

## Bluetooth

All Bluetooth keys are on layer 1: hold **L1** (inner right thumb key), then press a key on the left half.

- **BTClr** (`LShift`): clear the pairing on the currently selected Bluetooth profile.
- **BTAll** (`g`): clear the pairings on all Bluetooth profiles.
- **USB** (`z`): send keystrokes over USB.
- **BLE** (`x`): send keystrokes over Bluetooth (useful while charging over USB).
- **Reset** (`c`): restart the keyboard (`&sys_reset`); does not erase pairings or enter bootloader mode.

Each profile holds one paired device (computer, tablet, phone), so up to four devices can
be paired and switched between with L1 + A–F. When USB is plugged in, keystrokes go over
USB by default; use L1 + X to switch to Bluetooth while charging.

The left half connects to the host; the right half connects through the left, so both
halves need to be switched on.

### Pairing a new device

1. Unplug USB or press **L1 + X**.
2. Press **L1 + A–F** to pick an unused profile (or **L1 + LShift** to clear the current one).
3. Pair from the device. On Linux:

   ```
   bluetoothctl
   scan on                  # wait for "Eyelash Sofle"
   pair <address>
   trust <address>
   connect <address>
   ```

### Fixing a pairing that will not connect

After a settings reset or **L1 + LShift / G**, the keyboard forgets its pairing but the device still
remembers the old one, and they will not reconnect. Remove "Eyelash Sofle" from the device's
Bluetooth list (`bluetoothctl remove <address>` on Linux), clear the profile with **L1 + LShift**,
then pair again.

## Display

Both nice!view screens use [nice-view-gem](https://github.com/M165437/nice-view-gem)
(pinned to `v0.3.0` in `config/west.yml`). The right half shows an animated crystal; set
`CONFIG_NICE_VIEW_GEM_ANIMATION=n` in `config/eyelash_sofle.conf` to stop the animation and
save battery.

## Building

Pushing to `main` builds the firmware with GitHub Actions. Download the **firmware**
artifact from the run in the Actions tab. It contains:

- `eyelash_sofle_left nice_view_gem-nice_nano_v2-zmk.uf2` (left half, with ZMK Studio)
- `eyelash_sofle_right nice_view_gem-nice_nano_v2-zmk.uf2` (right half)
- `settings_reset-nice_nano_v2-zmk.uf2`

## Flashing

Flash one half at a time with only that half connected over USB (turn the other off):

1. Double-tap the reset button quickly; a `NICENANO` drive appears.
2. Copy that half's `.uf2` file onto it. The half reboots when done.

After flashing both halves, press reset on both at the same time so they re-pair.

### Settings reset

If the keyboard behaves strangely (wrong keymap, stuck modifiers, halves not pairing),
flash `settings_reset` to each half first, then that half's normal firmware. This wipes
Bluetooth pairings and any ZMK Studio changes, so remove the keyboard from your computers'
Bluetooth lists and pair again afterwards.

## ZMK Studio

Studio works over USB on the left half. Changes made in Studio are stored on the keyboard
only and are lost on a settings reset; Studio has no export. Copy any change you want to
keep into `config/eyelash_sofle.keymap`.

On Linux, add your user to the `uucp` group (Arch) so Studio can open the serial port.
On Wayland with NVIDIA, set `WEBKIT_DISABLE_DMABUF_RENDERER=1` if Studio fails with
"Error 71 (Protocol error)".

## Hardware notes from the original maker

- Contact for 3D model files or hardware problems: [380465425@qq.com](mailto:380465425@qq.com)
- `sofle-3D-MODEL.zip` contains the case model.
