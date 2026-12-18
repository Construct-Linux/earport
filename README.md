# EarPort (CONSTRUCT fork)

EarPort brings AirPods to GNOME's Quick Settings: battery, noise control, media
paused when they come off, and their microphone in high quality. A small
service, `earport-daemon`, talks to them over Bluetooth, and the GNOME Shell
extension shows it.

This is the fork CONSTRUCT ships. It follows upstream's `main` on the
`gnome-51` branch and targets GNOME Shell 51 only.

## Changes from upstream

- **The stem changes the track of what started last** (upstream #28). With
  several players playing, any of them could take it; and a player already
  playing when the service started was not known at all.
- **Muted stays muted through a call** (part of upstream #25). Zoom closes and
  reopens the microphone during a call; a microphone muted with the stem came
  back open. It is now unmuted once nothing has recorded for 10 seconds.
- **GNOME Shell 51 only**: `metadata.json` lists 51, and the fallbacks for
  older shells are gone.
- **Repository trimmed** to what the package is built from: no GitHub
  workflows, install scripts, distribution packaging, extensions.gnome.org zip,
  ESLint or Nix configuration.

## Installation

Construct's image carries the service and the extension in one package, built by
[`recipes/gnome-shell-extension-earport.yaml`](https://github.com/Construct-Linux/os/blob/main/recipes/gnome-shell-extension-earport.yaml).
For any other system, use [upstream's](https://github.com/Anoryth/earport#installation).

The service starts over D-Bus when the extension asks for it. Pair the AirPods
in Settings, Bluetooth.

## Building

```sh
meson setup build daemon -Dhd_mic=enabled
ninja -C build
dbus-run-session -- meson test -C build
```

## Usage

### Ear Detection & Media Control

By default, media will automatically pause when you remove one or both AirPods from your ears, and resume when you put them back in.

Press the stem twice to skip to the next track, or three times to go back. Without EarPort, the AirPods only send play/pause to Linux for these presses. Turn off **Change Tracks With the Stem** in the preferences to keep them as they are.

While an application records, press the stem once to mute or unmute the microphone, as in a call on an iPhone, with GNOME's microphone OSD: the HD microphone when the application records from it, otherwise the default input chosen in GNOME's settings. The microphone is back on when the recording ends. Outside a call, a single press still plays or pauses.

### Switching With Your Apple Devices (Experimental)

Turn on **Switch With Your Apple Devices** in the preferences. The computer then
presents itself as an Apple device to the AirPods, which reconnect briefly to
notice it. Nothing to change in the system's Bluetooth configuration: no Apple
`DeviceID` in `/etc/bluetooth/main.conf`, no root, no pairing again; the service
does it from your session, only while the option is on. From then on, as
between a Mac and an iPhone:

- the AirPods stay connected to the computer and to your iPhone (or iPad, or Mac) at the same time;
- they play from the one you start playing on: when another device takes them, playback pauses here, and resumes after a notification read aloud or a call;
- **Use on This Computer** in the menu brings them back at once;
- taking out one AirPod keeps the computer connected while it plays; if the other device was playing, the computer reconnects by itself in a few seconds, without notifications.

Getting there took a lot of research: the AirPods only share themselves
between Apple devices, and how they decide which device to keep is not
documented anywhere. EarPort's behavior was worked out by watching how a Mac
and an iPhone handle the AirPods, then checked in many live tests (switching
pods, calls, notifications, a third device), until the computer was treated as
the Mac is. The idea of presenting the computer as an Apple device comes from
[LibrePods](https://github.com/librepods-org/librepods). Reports of how it works
with your AirPods and devices are very welcome.

Limitations: tested with AirPods Pro 2 and an iPhone so far. With more than two
devices using them, the AirPods choose which ones they keep. The quiet
reconnection needs BlueZ 5.73 or later. While the option is on, other Apple
accessories nearby may also take the computer for an Apple device. Turning it
off stops EarPort's part (pausing, resuming, reconnecting); the AirPods may
keep the computer next to your iPhone until they next go back in their case.

### HD Microphone (Experimental)

The usual Bluetooth microphone switches the AirPods to the headset profile:
the sound drops to call quality while it is open. With **HD Microphone** on in
the preferences, EarPort adds an input named after your AirPods with "(HD)"
(for example "My AirPods (HD)"): their microphone arrives over EarPort's own
channel, in high quality, and playback stays in high quality. Choose it in
Settings › Sound, or in your call or recording app. The AirPods send their
microphone only while an app records from it, and Conversation Awareness is
paused meanwhile.

Construct's package is built with it: FFmpeg's AAC decoder and PipeWire are in
the image already.

### Battery Elsewhere

When the AirPods are not connected to the computer, the Quick Settings menu
still shows their battery if they are nearby, with "Other device" when your
iPhone (or another device) is using them. Inside a closed case, AirPods stay
silent: open the lid to refresh their levels.

## Credits

This project is based on the protocol reverse-engineering work from the [LibrePods](https://github.com/librepods-org/librepods) project by Kavish Devar. EarPort is an independent project and is not affiliated with LibrePods.

The HD microphone stream was worked out in LibrePods: protocol found by Kavish Devar and the LibrePods reverse-engineering community, first implemented by LuanAdemi ([LibrePods PR #655](https://github.com/librepods-org/librepods/pull/655)).

AirPods is a trademark of Apple Inc. This project is not affiliated with or endorsed by Apple.

## License

This project is licensed under the GNU General Public License v3.0 - see the [LICENSE](LICENSE) file for details.
