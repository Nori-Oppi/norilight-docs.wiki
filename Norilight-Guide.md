Norilight is the client: it streams games and desktops from a Norishine, Apollo, Vibepollo
or Sunshine host. First time? Start with the [Setup Guide](Setup-Guide).

* [Getting started](#getting-started)
* [Managing a Norishine host](#managing-a-norishine-host)
* [Tuning](#tuning)
* [Adaptive bitrate](#adaptive-bitrate)
* [Updating](#updating)
* [Resetting Norilight](#resetting-norilight)
* [Shortcuts while streaming](#shortcuts-while-streaming)
* [Command line](#command-line)

***

## Getting started

1. **Install.** Download from the [nightly release](https://github.com/Nori-Oppi/Norilight/releases/tag/nightly):
   - **Windows x64:** run the `-Setup.exe`. To skip installing, extract the ZIP and run
     `Norilight.exe` instead.
   - **macOS (Apple Silicon and Intel):** open the DMG and drag Norilight to Applications.
     Nightlies are unsigned, so right-click the app and choose **Open** the first time.
     Allow Local Network access when asked, or Norilight can't find your PC.
2. **Pick a starting profile.** On first launch, Norilight asks how you'll use it:

   | Starting point | What it sets up |
   | --- | --- |
   | **Gaming** | Fullscreen, V-Sync and frame pacing off, mouse captured. Frame rate follows your main display (60–240 FPS). |
   | **Work and desktop** | Borderless fullscreen at 60 FPS, V-Sync on, direct mouse control, and a cursor that can leave the stream. |
   | **Standard** | Norilight's defaults, ready to customise. |
   | **Existing settings** | Keep your current settings, copy the active profile, or import Moonlight's settings if they're on this PC. Moonlight's own settings are left untouched. |

3. **Pair with your host.** Your PC appears automatically on most networks. If it
   doesn't, add it by IP address with the **+** button.

## Managing a Norishine host

Norishine hosts have a seal on their icon. With
[Norishine](https://github.com/Nori-Oppi/Norishine) on the host, click the gear at the top
right of its tile (or right-click it) and choose **Host settings** (settings, restart)
or **Manage host** (apps, paired devices and displays, host load and streams under
**Stats**, and updating the host). First allow it on the host: in its web UI, open **Devices**, edit
this device, and under **Host management** choose **View** or **Manage**. Norilight signs
in with the certificate from pairing, never the web UI password.

## Tuning

Each profile has a **Tuning** choice (Settings, Picture): **Performance**, **Balanced**
(the default), **Quality** or **Off**. At every launch Norilight looks at this PC, the
display the stream opens on, the host and the network, and picks for that stream:

| | Performance | Balanced | Quality |
| --- | --- | --- | --- |
| Codec (when it's Automatic) | HEVC when both PCs do it in hardware | HEVC when both PCs do it in hardware | AV1 when both PCs do it in hardware, else HEVC |
| HDR | Off | Your setting | On when the display has HDR on and both PCs can do it |
| V-sync and frame pacing | Off (lowest latency) | Your settings | On (smoothest) |
| Start bitrate (when it's the recommended one) | Lower | From the network | Higher |
| Host encoder (Norishine) | Fastest preset | Host's settings | Higher-quality preset |

On a Norishine host the start bitrate comes from the link (Ethernet starts higher than Wi-Fi
or a VPN) and from earlier streams to that host on the same network: if the host had to
lower the bitrate, the next stream starts near what held; if it never had to, the next one
starts a bit higher (except with Performance, which keeps its lower start). Tuning never changes the profile itself; choose **Off** to use exactly
what's in the profile. The details are in Norishine's
[AUTOTUNE.md](https://github.com/Nori-Oppi/Norishine/blob/master/docs/AUTOTUNE.md).

## Optimise

**Optimise** (a Norishine host's menu) finds the best settings for the active profile and
that host. It runs about four short test streams of a moving test picture on the host, each
ten seconds, and measures what reaches the screen:

1. Each codec both PCs can do (H.264, HEVC, AV1) at the profile's resolution, frame rate
   and bitrate.
2. If none keeps up, a lower frame rate (60 fps), then 1080p.
3. Higher bitrates with the best one, while they still keep up.

A stream **keeps up** when at least 90 % of the frames are shown, at most 1 % are lost on
the network and at most 2 % are dropped for smoothness. Among those, the profile's
[Tuning](#tuning) goal decides: **Performance** takes the lowest latency (host, decoding and
rendering per frame), **Quality** the most efficient codec (AV1, then HEVC, then H.264),
**Balanced** and **Off** the most efficient one within 1 ms of the lowest latency; then the
highest bitrate.

**Save** writes the codec, bitrate (and resolution or frame rate, if they had to drop) to
the profile and turns off the automatic bitrate, so Tuning no longer picks those for this
profile. **Undo Optimise** puts the earlier values back.

On hosts where this device has the **Change Host Settings** permission, Optimise first runs
the host's [encoder test](Norishine-Guide#encoder-test) and offers its preset under
**Host**, with **Apply** and **Undo**. Quit any running app on the host first; leave the PC
alone while it runs.

## Adaptive bitrate

On a Norishine host, a stream follows the network: when frames are lost or the round-trip
time climbs, the host lowers the bitrate or adds error correction, and once the network is
clean again it climbs back to the bitrate in your profile, never above it. Norilight helps by
reporting what it measures once a second. The performance stats (Ctrl+Alt+Shift+S) show it
as **Host bitrate** (now / your bitrate) and **FEC**; **Host busy** or **Decoder busy** means
a machine, not the network, is the limit, so a lower resolution or frame rate would help more.

It's on by default and set on the host (**Adapt to the network** in its network settings).
Set your profile's bitrate to the most you'd want, or leave it at the recommended one and let
[Tuning](#tuning) pick it: the host only goes lower when it must.

## Changing settings during a stream

With a Norishine host, **Ctrl+Alt+Shift+O** opens **Stream settings** over the stream:
**Bitrate**, **Error correction**, **Encoder preset**, **Resolution**, **Frame rate** and
**Codec**. Up and Down pick a line, Left and Right change it (changed values get a `*`),
**Enter** applies everything at once, **Esc** closes without changing anything.

The stream keeps going: the picture stops for a fraction of a second while the host and
Norilight switch over, and you stay connected. A bitrate you pick here is the most the host
uses from then on; it still goes lower when the network needs it. Codecs are the ones both
PCs can stream right now (no H.264 for an HDR stream). A new resolution scales the host's
screen; a virtual display keeps the size it started with. These changes are for this stream
only: your profile keeps its settings.

Other hosts (Apollo, Sunshine) can't do this: change the profile and start the stream again.

## When the host restarts or updates

When a Norishine host restarts (an update, or **Save and restart** for a setting that needs
it), Norilight shows **Waiting for <host>...** instead of an error, and starts the same app
again once the host is back. A restart takes a few seconds; an update about a minute.
**Cancel** stops waiting.

## Updating

Norilight checks for a newer nightly each time it starts. When one is available, an update
button appears in the toolbar. Click it and choose **Install and restart**:

- **Windows (installed):** Norilight downloads the new installer, checks it, and installs
  it over the current version. Windows asks for permission, then Norilight reopens.
- **Windows (ZIP):** Norilight downloads the new ZIP and replaces its own files once it
  has closed, keeping your portable settings, then reopens.
- **macOS:** Norilight downloads the new DMG and replaces the app in place, then reopens.
  If it can't write to the app's folder, it opens the DMG so you can drag the app over.

Settings live in your user profile (or next to `Norilight.exe` for the ZIP), so updates
keep them. Uninstalling on Windows also leaves them in place.

The version shown in Norilight (top right of Settings, or `Norilight --version`) is the
nightly's name, such as `nightly-20261115-0f4841b`: the build date and commit.

New nightlies are built daily at 20:17 Europe/Amsterdam time, when `main` has changed.
They are unsigned pre-releases. Builds you compile yourself don't check for updates.

## Resetting Norilight

**Settings > Network & diagnostics > Reset Norilight** starts over, for example when a broken
setting is hard to find. After you confirm, Norilight closes, moves its settings to a backup
and opens again in the first-start wizard. `Norilight --reset` does the same from the
command line. Close any streams first.

Nothing is deleted. Everything Norilight stores goes into the backup: settings, profiles,
added and paired PCs, and the client identity hosts know it by. So after a reset, each host
has to be paired again (it sees a new device; remove the old one from its device list).

Where the backup goes, named with the date and time of the reset:

| Norilight | Settings | Backup |
| --- | --- | --- |
| Windows, installed | Registry, `HKEY_CURRENT_USER\Software\Norilight\Norilight` | The key `Norilight-backup-<date>-<time>` next to it |
| Windows, ZIP (portable) | The `Norilight` folder next to `Norilight.exe` | The folder `Norilight-backup-<date>-<time>` next to it; `portable.dat` stays, so it stays portable |
| macOS | `~/Library/Preferences/com.moonlight-stream.Norilight.plist` | `~/Library/Preferences/Norilight-backup-<date>-<time>/Norilight.ini` |
| Linux | `~/.config/Norilight/Norilight.conf` | The folder `~/.config/Norilight-backup-<date>-<time>` |

To undo a reset, quit Norilight and put the backup back: rename the backup folder (or, on
Windows, the registry key with Registry Editor) to `Norilight`, replacing the new one. On
macOS the backup is a copy of the preferences in `.ini` form, not the original file. Norilight's log (`Norilight-<time>.log`, in the temp folder or next to a portable
`Norilight.exe`) names the backup on the line starting with `Reset:`.

## Shortcuts while streaming

**Settings > Shortcuts** lists every keyboard and controller shortcut. The most useful:

| Shortcut | What it does |
| --- | --- |
| Ctrl+Alt+Shift+Q | End the stream |
| Ctrl+Alt+Shift+Z | Release or recapture the mouse and keyboard |
| Ctrl+Alt+Shift+X | Switch between fullscreen and windowed |
| Ctrl+Alt+Shift+L | Keep the cursor inside the stream window, or let it out |
| Ctrl+Alt+Shift+K | Send system keys to the host, or keep them on this PC |
| Ctrl+Alt+Shift+V | Type this PC's clipboard text into the host |
| Ctrl+Alt+Shift+S | Show or hide performance stats |
| Ctrl+Alt+Shift+R | List Apollo server commands (1–9 runs one, Esc closes) |
| Ctrl+Alt+Shift+O | Stream settings: bitrate, resolution, codec and more without reconnecting (Norishine) |

## Command line

`Norilight pair <host> --pin 1234`, `Norilight stream <host> <app>`, `Norilight list <host>`
and `Norilight quit <host>` work as in Moonlight; `Norilight --help` lists the options.
`Norilight --reset` starts over with fresh settings ([Resetting Norilight](#resetting-norilight)).
Scripts that capture Norilight's output must keep reading it while it runs. If nobody
reads the pipe, Norilight pauses as soon as it fills, which can make pairing time out.
