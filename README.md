# ZMK config for beekeeb Toucan2 Keyboard

[The beekeeb Toucan2 Keyboard](https://beekeeb.com/introducing-toucan2/) is a wireless split 42-key column-stagger keyboard with a nice!view display and an Azoteq TPS43 multitouch trackpad.

**This configuration targets Toucan2, not the original Toucan with its round
Cirque trackpad.** Although the shield names remain `toucan_left` and
`toucan_right`, the hardware configuration and drivers are for the square
Azoteq pad. Original-Toucan firmware can type on Toucan2 while leaving its
touchpad completely nonfunctional.

## Keymap

Edit `config/toucan.keymap`. The shield's default keymap includes this file so
local builds and GitHub Actions use the same layout.

The layout follows [my Corne configuration](https://github.com/mikekinsman/corne-wireless-view-zmk-config),
including its layer-tap thumbs, tap-Windows/hold-Alt key, and archive-mail macro.
The base layer is:

```text
Tab    Q W E R T       Y U I O P     Backspace
Shift  A S D F G       H J K L ;     '
Ctrl   Z X C V B       N M , . /     Enter
       Esc Win/Alt Home/SYM   End/NUM Space Delete
```

`Home/SYM` taps Home and holds layer 2 (SYM). `End/NUM` taps End and
holds layer 1 (NUM). `Win/Alt` taps Windows and holds Alt, just as on the
Corne; holding it is deliberately not a way to send Windows shortcuts.
Both layer keys are the thumb keys closest to the center gap; Space is the
right middle thumb key.

The top-left key (normally Tab) is Grave/backtick on NUM and Tilde on SYM.
Their top rows mirror the unshifted and shifted number row on a full-size
US keyboard: `` ` 1 2 3 4 5 6 7 8 9 0 `` and `~ ! @ # $ % ^ & * ( )`,
followed by Backspace.

| Action | Physical keys |
| --- | --- |
| Windows voice typing (Win+H) | Hold the left innermost thumb (SYM), then press G |
| Windows screenshot (Win+Shift+S) | Hold the right innermost thumb (NUM), then press Enter (right bottom outer key) |
| Unlock ZMK Studio | Hold the left innermost thumb (SYM), then press B; both keys are on the left half |
| Bluetooth profiles 0 / 1 | Hold NUM, then press Z / X |
| Archive mail (Ctrl+Shift+1) | Hold SYM, then press the left bottom outer key (normally Ctrl) |
| Extra layer (3) | Hold NUM, then hold the left innermost thumb; or hold SYM, then hold the right innermost thumb |

Voice typing and Studio unlock occupy previously transparent SYM-layer keys.
The screenshot macro replaces the Corne's Ctrl+Shift+S with Win+Shift+S.
Shifted symbol aliases are written without redundant extra Shift wrappers.
The Corne's explicit Extra-layer access replaces the Toucan's automatic
tri-layer activation. Layer 4 is Mouse; layers 5 and 6 remain reserved for Studio.

### Touch-activated Mouse layer (4)

Touching the pad activates Mouse; lifting your finger returns to the
underlying layer. All letter keys fall through, while the six thumbs become
the vendor's mouse-button bindings:

```text
Left outer -> center:   Middle-click  Left-click   Right-click
Right center -> outer: Left-click    Right-click  Middle-click
```

Lift your finger before using the normal thumb/layer combinations, since
Mouse temporarily replaces those thumb bindings. NUM, SYM, Extra, voice
typing, screenshots, Studio unlock, and Bluetooth controls are otherwise
unchanged.

### Bluetooth devices and profiles

Bluetooth profiles are saved host pairings, not keymap layers. Five host
profiles (0-4) are available. For example, use profile 0 for a desktop,
profile 1 for a laptop, and profile 2 for a tablet.

To pair another device, select an unused profile, then find the Toucan in
that device's Bluetooth settings and pair it. After pairing each device once,
select its profile whenever you want it to receive typing; do not clear and
re-pair every time you switch.

Hold Extra using either sequence above, then use these left-side keys:

| Physical key | Bluetooth action |
| --- | --- |
| A / S / D / F / G | Select profile 0 / 1 / 2 / 3 / 4 |
| Z / X | Previous / next profile (wraps around) |
| Left home-row outer key (normally Shift) | Clear the selected profile's pairing (`BT_CLR`) |

**Clear is destructive for the selected profile.** Use it only to replace
that profile's device or repair a broken pairing. First select the intended
profile, then clear it; also remove/forget the Toucan in the old host's
Bluetooth settings before pairing again. The other host profiles are retained.
There is deliberately no clear-all shortcut. These controls manage host
pairings, not the wireless link between the two keyboard halves.

When USB is connected, keyboard output may still be routed to USB; switching
Bluetooth profiles does not itself change USB/Bluetooth output selection.
See the [ZMK Bluetooth documentation](https://zmk.dev/docs/keymaps/behaviors/bluetooth)
for pairing details.

## Toucan2 touchpad and display

The hardware and gesture setup is adapted from the
[official Toucan2 firmware](https://github.com/beekeeb/zmk-keyboard-toucan2).
The vendor documents the square pad as an
[Azoteq TPS43](https://docs.beekeeb.com/toucan2-keyboard/convert-toucan-to-toucan2).
It is not the original Toucan's Cirque Pinnacle SPI device.

- The right half uses the TPS43 over I2C at address `0x74`, with the vendor's
  wiring, orientation, reset/data-ready pins, sensitivity, and power settings.
- The left half receives split touchpad events and handles pointer movement,
  scrolling, zoom, touch-layer activation, and swipe shortcuts.
- Single tap, two-finger tap, press-and-hold, two-finger scrolling, pinch zoom,
  and three-finger swipes are enabled using the vendor's settings.
- `TOUCAN_WIN_MODE` is enabled in `boards/shields/toucan/toucan.dtsi`:
  pinch zoom sends Ctrl+Minus/Equals; directional swipes use the vendor's
  Windows bindings (Win+Tab, Win+Right, Win+D, Win+Left).
- Holding NUM or SYM still converts pointer motion into scrolling, using the
  Toucan2 scroll scaling. Keep those layer numbers at **1 and 2**, and Mouse
  at **4**, since the input processors reference them.
- `config/west.yml` selects ZMK **v0.3**, `beekeeb/zmk_driver_azoteq`, and
  `beekeeb/zmk-input-zoom`. Do not substitute the Corne or Toucan1 manifest.

Gestures are translated into mouse/key events by the firmware; this does not
make it a Windows Precision Touchpad exposing raw multitouch contacts.
Physical touchpad behavior still needs to be checked after flashing.

The nice!view module is the official Toucan2 implementation from commit
`6882c95bec5be89988e90feb621f78a7511e9ed7`. The left shield explicitly selects
`CONFIG_TOUCAN_STATUS_SCREEN=2`, which draws the circular/dotted battery
indicators. Styles 0 and 1 are also available through that setting.
Both halves retain the 2048-byte input thread stack, sleep settings,
battery reporting, and LED adapter; USB Studio remains enabled on the left.

The old `config/toucan_left.conf` and `config/toucan_right.conf` symlinks pointed
to a nonexistent `toucan.conf`. They are removed so Windows checkouts do not
try to parse the link text as Kconfig. Both halves still load their real
shield defaults from `boards/shields/toucan/toucan_left.conf` and
`toucan_right.conf` automatically.

## Build locally on Windows

This repository is a **configuration and hardware module**, not a complete
ZMK/Zephyr checkout. West downloads the firmware and its dependencies using
`config/west.yml`.

Install [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/)
with its WSL 2 backend, start it in Linux-container mode, and make sure
`docker version` works in PowerShell. No native Windows Zephyr toolchain is
needed. Allow several GB of disk space and an internet connection for the
first build.

Run the following in **PowerShell 7**. Host paths are Windows paths; the
paths inside the container's shell script are Linux paths.

```powershell
Set-Location C:\github\zmk-keyboard-toucan
$Repo = (Get-Location).Path
$Output = Join-Path $env:USERPROFILE 'toucan-firmware'
New-Item -ItemType Directory -Force -Path $Output | Out-Null

$Build = @'
set -eu
mkdir -p config
cp -RL /toucan/config/. config/
if [ ! -d .west ]; then
    west init -l config
fi
west update --fetch-opt=--filter=tree:0
west zephyr-export

west build -p always -s zmk/app -d build/left -b seeeduino_xiao_ble \
    -S studio-rpc-usb-uart -- \
    -DSHIELD="toucan_left rgbled_adapter nice_view_gem" \
    -DZMK_CONFIG=/work/config -DZMK_EXTRA_MODULES=/toucan \
    -DCONFIG_ZMK_STUDIO=y

west build -p always -s zmk/app -d build/right -b seeeduino_xiao_ble -- \
    -DSHIELD="toucan_right rgbled_adapter" \
    -DZMK_CONFIG=/work/config -DZMK_EXTRA_MODULES=/toucan

cp build/left/zephyr/zmk.uf2 /artifacts/toucan2_left.uf2
cp build/right/zephyr/zmk.uf2 /artifacts/toucan2_right.uf2
'@
$Build = $Build.Replace("`r", "")

docker run --rm `
    --mount "type=bind,source=$Repo,target=/toucan,readonly" `
    --mount "type=volume,source=toucan2-build-v03,target=/work" `
    --mount "type=bind,source=$Output,target=/artifacts" `
    --workdir /work `
    zmkfirmware/zmk-build-arm:3.5 sh -c $Build
if ($LASTEXITCODE -ne 0) { throw 'Firmware build failed; do not flash old output files.' }

Get-ChildItem $Output -Filter '*.uf2'
```

The image's `3.5` tag matches the Zephyr version used by this repository's
ZMK v0.3 manifest. Keep the existing `seeeduino_xiao_ble` board name; newer
ZMK documentation uses different board names that do not apply to this pin.
`ZMK_EXTRA_MODULES` is essential for finding this repository's Toucan and
display shields. The other driver modules are discovered through West.

Rerun the same commands after editing the keymap. The Docker volume caches
downloaded dependencies between runs; each half gets its own pristine build.
The repository is mounted read-only and build files stay out of the checkout.
The resulting files are in `$env:USERPROFILE\toucan-firmware`.

### Flash and Studio settings

1. Save a copy of any existing Studio keymap before replacing it.
2. Connect one half over USB, enter its UF2 bootloader using the board's reset
   procedure (normally a quick double-press of reset), and copy the matching
   `toucan2_left.uf2` or `toucan2_right.uf2` onto the bootloader drive. Repeat
   for the other half. Do not interchange the two files.
3. Connect the **left half** over USB and open [ZMK Studio](https://zmk.studio/)
   in Chrome/Edge. Unlock it with SYM+B once the new stock keymap is active.

**Previously saved Studio changes can override the compiled keymap even after
flashing.** If the old layout remains active or the Mouse layer is missing
from Studio's layer list, unlock using the existing binding, open the
**Toucan** device-name dropdown at the top center of Studio, and choose
**Restore Stock Settings**. Confirm the same action in the dialog to load
the new compiled layout. "Stock" means this firmware's compiled custom
keymap, not the vendor's original keymap; Bluetooth pairings are retained.
In this repository's original layout, unlock was NAV+Z
(hold the left middle thumb and press Z). Restoring stock settings discards
Studio keymap edits.

For the Toucan1-to-Toucan2 correction, flash **both** new `toucan2_*.uf2`
files, not the earlier `toucan_*.uf2` files. No settings reset or Bluetooth
pairing clear is normally needed. If a saved Studio keymap hides the new
Mouse-layer buttons, restore stock settings as described above.

`build.yaml` also includes a `settings_reset` image for recovery. It is not
needed for a normal keymap update: it erases persistent settings, including
Bluetooth pairing information, so do not flash it routinely.

### GitHub Actions alternative

The existing workflow builds both halves and a settings-reset image whenever
you push. Download the `firmware` artifact from the completed **Build ZMK
firmware** run. The same keymap and hardware configuration are used there.

# License

The code in this repo is available under the MIT license.

The included shield nice_view_gem is modified from https://github.com/M165437/nice-view-gem licensed under the MIT License.

ZMK code snippets are taken from the ZMK documentation under the MIT license.

The embedded font QuinqueFive is designed by GGBotNet, licensed under under the SIL Open Font License, Version 1.1.
